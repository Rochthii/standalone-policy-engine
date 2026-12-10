# AGENT_TOOLING_SPEC.md — Bounded AI-Agent Tooling Contract (V2)

> **Authority:** [`CURRENT_STATE_AUDIT.md`](./CURRENT_STATE_AUDIT.md), [`CANONICAL_BUSINESS_INTENT.md`](./CANONICAL_BUSINESS_INTENT.md) and [`APPROVAL_CAPABILITY.md`](./APPROVAL_CAPABILITY.md).
> **Scope:** One Odoo 17 `purchase.order` confirmation boundary (`action:CONFIRM_PURCHASE_ORDER`) under one-hop human-to-agent delegation.

## 1. Agent Proposal Schema (Untrusted Tool Input)

In V2, the AI agent is modeled as a non-human software principal that proposes a business tool call under an active delegation grant. Caller-supplied business fields (amount, vendor, currency, lines) are **untrusted proposals**, never authoritative authorization inputs.

```json
{
  "type": "function",
  "function": {
    "name": "tools_erp_confirm_purchase_order",
    "description": "Propose confirmation of an Odoo 17 purchase order under bounded one-hop delegation. The Odoo PEP reconstructs authoritative CBI v1 from locked database records before calling the PDP.",
    "parameters": {
      "type": "object",
      "properties": {
        "order_id": {
          "type": "integer",
          "description": "Persisted Odoo purchase.order numeric ID, e.g. 42"
        },
        "command_id": {
          "type": "string",
          "description": "Stable 256-bit base64url idempotency key for retries of the same logical command"
        },
        "currency": {
          "type": "string",
          "enum": ["USD", "VND", "EUR"],
          "description": "Optional proposal code; authoritative currency is read from locked purchase.order.currency_id"
        },
        "justification": {
          "type": "string",
          "description": "Optional rationale recorded for operator context; excluded from CBI v1"
        }
      },
      "required": ["order_id"]
    }
  }
}
```

The schema's currency enum describes accepted proposal syntax only. Both the delegation grant (`currency_id`, `max_amount`) and the PDP policies enforce currency-scoped rules: the seeded policies explicitly authorize USD rules only, so EUR/VND requests fail closed unless explicitly configured.

---

## 2. Authoritative PEP-to-PDP Packaging (CBI v1 + Proof V2)

The Odoo PEP (`custom_addons/pdp_authorizer`) **never** signs caller-supplied floats or truncated integers. Before calling `CheckAccess` over mTLS with a tenant-bound HS256 JWT:

1. Lock and re-read `purchase.order`, `purchase.order.line`, and the active `pdp.delegation.grant` from PostgreSQL (flushing pending line fields first).
2. Convert stored PostgreSQL `NUMERIC` `amount_total` into exact integer minor units (`amount_minor`) using `currency_scale`; reject floats, rounding, overflow, or grant/PO currency mismatch.
3. Compute deterministic `line_digest`, `state_witness`, canonical intent bytes (`cbi.v1`), and `intent_hash = SHA-256(canonical_intent_bytes)`.
4. Sign `v2.<kid>.<hmac>` using the dedicated delegation key ring (`PDP_DELEGATION_KEYS_JSON`) — strictly separated from the PDP approval key ring (`PDP_APPROVAL_KEYS_JSON`).

No V1 fallback is permitted on the protected numeric `purchase.order` route.

---

## 3. Decision & Approval State Machine (V2)

On the protected agent route:
- `ALLOW` (without obligations) executes the guarded confirmation and consumes the command atomically in the same Odoo/PostgreSQL transaction.
- `ALLOW` **with `REQUIRE_HUMAN_APPROVAL`** transitions the PO to the non-final `to approve` state, reconstructs and persists the post-transition pending CBI (`pdp.approval.request`), schedules an Odoo Activity (**notification only**, never approval evidence), and commits **without holding row locks** while awaiting human review.
- `DENY` is **always a hard denial** (fail-closed rollback), even if an obligation is attached; an `ApprovalCapability v1` can never override a `DENY`.

```mermaid
stateDiagram-v2
    [*] --> Agent_Proposal : Agent calls tool with order_id + command_id
    Agent_Proposal --> PEP_Reconstruct_CBI : Lock & read authoritative PO/lines/grant from PostgreSQL
    PEP_Reconstruct_CBI --> PDP_CheckAccess : mTLS + JWT + CBI v1 + Proof V2

    PDP_CheckAccess --> Direct_Commit : ALLOW (no obligation, within grant & policy cap)
    PDP_CheckAccess --> Pending_Review : ALLOW + REQUIRE_HUMAN_APPROVAL
    PDP_CheckAccess --> Hard_Deny : DENY (SoD / revoked / excess cap / invalid proof)

    Direct_Commit --> Executed : Consume command + confirm PO atomically in 1 DB tx
    Executed --> [*]

    Pending_Review --> Waiting_Human : Persist post-transition CBI + to approve; release DB locks
    Waiting_Human --> AC_Issued : Independent human passes SoD & live PDP -> IssueApprovalCapability (AC v1)
    Waiting_Human --> Rejected_Or_Expired : Rejected / invalidated / expired

    AC_Issued --> Final_Revalidate : Agent retries same command_id; lock PO/lines/fences
    Final_Revalidate --> Executed : CBI/AC/approver/agent/fences/deferred deadline all pass -> atomic commit
    Final_Revalidate --> Invalidated : Material edit / revoked / policy change / expired -> fail closed

    Hard_Deny --> Rollback : Raise AccessError (no persistent mutation)
    Rollback --> [*]
    Rejected_Or_Expired --> [*]
    Invalidated --> [*]
```

### 3.1. Observable Outcomes per PDP Decision

| PDP Response | PEP / ERP Persistence Effect | Agent Runtime Behavior |
|---|---|---|
| **`ALLOW`** (no obligation) | Locks fences, confirms PO (`purchase`), marks attempt `executed` atomically in one transaction. | Complete tool call; identical retry returns terminal result without re-running mutation. |
| **`ALLOW` + `REQUIRE_HUMAN_APPROVAL`** | Persists non-final `to approve`, one pending `pdp.approval.request` (exact post-transition CBI), and notification Activity; releases locks. | Pause execution until an independent human issues `ApprovalCapability v1`, then re-invoke with the same `command_id`. |
| **`DENY`** (with or without obligation) | Raises `AccessError` and rolls back; zero unauthorized persistent business mutation. | Abort execution; never attempt approval override for a `DENY`. |
| **Transport / Verifier Outage** | Fails closed; leaves `approved` capability unconsumed and PO non-final for safe retry. | Retry idempotently with the same `command_id` once PDP recovers. |
