---
realm: Principles
kind: glossary
created: 2026-12-11
updated: 2026-12-11
status: draft
aliases:
  - Control (Disambiguation)
  - Senses of Control
---

# Control Terminology

The word *control* names several unrelated ideas in systems modeling. They meet in real systems, but none of them is a kind of another, and an unqualified "control" should not stand for any of them.

| Term | Question it answers | Entry |
| --- | --- | --- |
| **Control flow** | Which step, operation, or continuation becomes enabled and follows another? | [[Control Flow]] |
| **Interaction control flow** | Which participant actively drives each operation at an interaction boundary? | [[Interaction Control Flow]] |
| **Feedback control** | How do observations of behavior adjust a setting toward an objective over time? | [[Control Theory]], [[Control Models]] |
| **Operational control** | Who may change a running system's behavior or settings, and through which channel? | [[Operational Control]] |
| **Overload control** | How much work may arrive, be in progress, or be repeated when load exceeds capacity? | [[Overload Control]] |
| **Flow control** | How does a receiver's capacity regulate the work offered across an interaction edge? | [[Flow Control]] |
| **Admission control** | Should this work be accepted at this boundary? | [[Admission Control and Load Shedding]] |
| **Concurrency control** | Which interleavings of concurrent histories are valid? | [[Concurrency Control]] |
| **Congestion control** | How should senders adjust offered load to the capacity of a shared network path? | [[Flow Control]] |

## How the Senses Relate

**Control flow** is about progression. It shares only the word with the others.

**Concurrency control** is about correctness of concurrent histories. It is unrelated to how many units run at once, which is [[Concurrency Limiting|concurrency limiting]], an overload-control mechanism.

**Overload control, feedback control, and operational control** fit together in one arrangement:

- An overload-control mechanism, such as a [[Rate Limiting|rate limit]], a concurrency limit, or a [[Circuit Breaking|circuit breaker]], has a **setting**.
- The setting can be fixed in configuration, changed by an operator through **operational control**, or adjusted from observations by **feedback control**.
- An adaptive mechanism is the mechanism with its setting adjusted by a [[Control Models|control model]]. The mechanism defines what is limited and how excess work is handled; the controller defines only the value.

Flow control, admission control, and congestion control are members of the overload-control family, each named for the quantity or boundary it controls.

## Related Terms

- **Controlled variable.** The quantity a feedback controller regulates, such as latency or queue age.
- **Manipulated variable.** The setting a controller changes, such as a rate or permit count. It is distinct from the controlled variable.
- **Control plane.** The channel through which operational control is exercised. It is distinct from the data plane that carries ordinary work.
- **Throttling.** A response to an exceeded limit, usually delaying or pacing work, though some services use it for rejection. See [[Rate Limiting]].

## Formal relations

- `documents`: [[Control Flow]] — Distinguishes progression from the other uses of the word control.
- `documents`: [[Control Theory]] — Locates feedback control relative to the mechanisms it can adjust and the authority it needs.
- `documents`: [[Operational Control]] — Identifies operational control as the authority and channel through which any setting changes in a running system.
- `documents`: [[Overload Control]] — Identifies overload control as the family of mechanisms whose settings feedback and operational control change.
- `documents`: [[Concurrency Control]] — Separates concurrency control, which concerns valid histories, from concurrency limiting.
