---
realm: System Graph
kind: example
created: 2026-12-13
updated: 2026-12-13
status: draft
---

# Refund Obligation Example

A merchant accepts a request to refund a payment before learning whether the processor captured it. The customer can see *refund pending* even though the merchant cannot yet send a refund. This example covers one full refund per capture.

## Responsibility and eligibility

| Question | Evidence at the merchant |
| --- | --- |
| Who owes the next action? | A committed [[Transition|transition]] records the refund intent and a stable request key. |
| Can the merchant initiate the refund? | The intent is outstanding, the capture reference is known, and no refund receipt has been recorded. |
| Did the processor issue the refund? | The processor confirms a refund under that key for that capture. A timeout leaves this question open. |
| Can the merchant report completion? | An authorized transition commits the confirmed reference against the original obligation. |

The merchant owes an [[Effect|effect]] from the moment it accepts responsibility. A state that permits an action does not by itself establish that responsibility. The processor's result is constitutive of the refund. A [[Receipt|receipt]] for local admission establishes only that the merchant accepted the work.

An implementation can derive necessary eligibility conditions from the transition that records the result. For example, it can test for a capture reference before making a request. A check on the processor's returned reference must wait for the reply. A disjunction such as “the order is approved **or** the response carries an override” cannot safely be reduced to its first term. Completion checks the current state and the actual response together.

## A lost reply

1. The merchant commits the intent and its key. Two staff members retry the same command. Both observe the same obligation.
2. The capture reference arrives. A worker submits the refund under the retained key. The processor refunds the payment, but the worker crashes before receiving the reply.
3. A replacement looks up the same key. It can resubmit only when the provider's [[Idempotency|idempotency]] and lookup contract makes that safe. A new key could cause a second refund.
4. The merchant commits the original reference. A late worker cannot overwrite it.

If eligibility changes after dispatch, the [[Distributed Failure Scenarios|ambiguous outcome]] still requires [[Recovery|reconciliation]]. A no-longer-eligible order is no proof that money stayed put. A system that allows revocation must retain the original identity and provide a recovery path independent of permission to initiate new work. If evidence expires, the merchant needs an explicit unresolved disposition or intervention.

## Realization and evidence

An entity row can serve as an [[Outbox|outbox]] when it durably retains the obligation, the key, and enough information to reconstruct the same request. A separate outbox entry committed alongside the entity can serve the same purpose. Polling and broker delivery change how workers discover work. Neither a worker claim nor a broker acknowledgment proves that the processor refunded the payment.

To test a change of worker, lose the capture reply and the refund reply in separate runs. Keep the original stores and replace the worker while the result is unknown. Inspect the processor's independent ledger for one capture and one linked refund, then compare both references with the merchant's final state. As a control, change the replacement's refund key after a lost refund reply. A ledger showing two refunds refutes the guarantee even if the merchant displays only one.

## Formal relations

- `corresponds_to`: [[Effect Models]] — Traces an outstanding request through execution, recovery and the transition that records its outcome.
- `corresponds_to`: [[Interaction Bindings]] — Relates an enduring request identity to interchangeable worker and transport arrangements.
