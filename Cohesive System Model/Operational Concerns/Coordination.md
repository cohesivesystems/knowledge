---
realm: Operational Concerns
kind: operational-concern
created: 2026-06-24
updated: 2026-12-11
---

# Coordination

Coordination answers: how is multi-step or multi-participant work made coherent across [[Observer|observers]]?

Coordination defines how multiple transitions, observers, stores, processes, projections, or external systems are made to move together without losing the semantic meaning of the work.

[[Interaction]] provides the edges through which participants affect, observe, or signal one another. Coordination asks whether the resulting multi-participant behavior is coherent with the intended invariants, ordering, failure handling, and commitment boundaries.

In a distributed computation, participants take local steps that together produce a result. An [[Interaction Protocols|interaction protocol]] constrains the exchanges participants may make. Coordination asks whether those exchanges and local steps together preserve the required invariants and make progress under the stated assumptions. [[Orchestration and Choreography|Orchestration and choreography]] describe how authority over that progress is allocated among participants.

[[Business Transactions]] are a common reason coordination is needed: business-level work often composes several local transitions, interactions, persistence boundaries, retries, and recovery paths into one domain outcome.

## Broad and Narrow Senses

This note uses "coordination" in a broad sense: everything that makes multi-participant work coherent. The distributed-systems literature also uses a narrow, technical sense: participants must wait for, or agree on, information they cannot obtain locally before they act. Coordination avoidance, the [[CALM Theorem|CALM theorem]], and the [[CAP Theorem|CAP theorem]] use the narrow sense. Several formal accounts make it precise:

- **[[Relational Transducer Networks|Transducer networks]] (Ameloot, Neven, and Van den Bussche).** A network is coordination-free when, for every input, some distribution of that input lets it produce the full output without reading any messages. Communication is then needed only to move data, not to establish agreement.
- **Coordination-free execution (Bailis et al.).** Each transaction can execute and commit using only the state of the replica it runs on, with no synchronous communication with other replicas. Invariant-preserving, convergent execution is achievable this way exactly when the transactions are [[Invariant Confluence|invariant-confluent]] with respect to the invariant.
- **Commitments ([[Complete CALM]]).** A commitment is an output event that removes possibilities the specification does not require removing, so that no remaining possibility subsumes them. Coordination is what enforces commitments consistently across participants. Locks, timestamps, quorums, and consensus are such mechanisms.

The two senses diverge on mechanisms such as [[CRDTs]], idempotent receivers, and monotone choreography. These achieve coherence in the broad sense while remaining coordination-free in the narrow sense.

Mechanisms for coherent multi-participant work include the following. Transactions, two-phase commit, and consensus coordinate in the narrow sense. CRDTs and idempotent receivers avoid it.

- Local transactions.
- Distributed transactions.
- [[Two-Phase Commit]].
- [[Consensus]] and [[Consensus Protocols|consensus protocols]].
- [[Transactional Outbox]] and [[Outbox|outbox]].
- [[Transactional Inbox]] and idempotent receivers.
- [[CRDTs]].
- [[Sagas|Sagas]] with compensation.
- [[Durable Execution|Durable execution]] with resume.
- [[Orchestration and Choreography|Choreography]] through events, protocols, or shared media.
- [[Process Managers|Process managers]] as orchestration.
- Projection update protocols.

## Orchestration and Choreography

[[Orchestration and Choreography|Orchestration and choreography]] describe where process control lives.

In orchestration, one logical [[Process Managers|process manager]] owns enough process execution state to decide next steps, direct participants, observe progress, retry, compensate, or complete the process. A [[Sagas|saga]] orchestrator, durable workflow, index rebuild coordinator, backfill controller, or approval workflow is orchestrated when that logical process manager controls the run, even if the physical node holding the role changes after restart or failover.

In choreography, no single process manager controls the whole execution. Participants follow local rules over shared events, messages, logs, topics, membership state, or protocols. Choreography can still have a shared global protocol and a singular goal; the process exists, but its execution is distributed across participant behavior.

Paxos is closer to choreography than an orchestrated index rebuild. It has a shared replicated-state-machine goal and often a leader or proposer, but no node simply runs the whole algorithm. Proposers, acceptors, and learners follow protocol-local rules, and a value is authorized by quorum state rather than by a process manager's private execution state. An index rebuild coordinator, by contrast, commonly assigns work, monitors workers, records progress, retries failed ranges, and decides completion for one logical rebuild process.

## Ordering, Intent, and Coordination Avoidance

When sequence carries semantic meaning, [[Ordering|ordering]] makes it explicit in the model. If `A then B` and `B then A` collapse into the same result, the model may lose intent, causality, auditability, or invariant context. Ordered, non-commutative histories are therefore valuable when the domain needs to preserve what happened before what.

Preserving order across distributed boundaries usually requires coordination. Coordination may add latency, reduce availability under partitions, constrain throughput, or create operational coupling. The design question is whether the domain invariant really requires the order being preserved.

[[Consensus]] is the coordination primitive for agreeing on one decision, value, or ordered position at a boundary. It can be used to construct linearizable replicated state by deciding a common sequence of operations and applying the same sequential transition rules at each replica. This makes consensus powerful, but also makes its costs explicit: quorum communication, persistence, membership, failure handling, and timing assumptions become part of the boundary's operational concerns.

In terms of [[Synchrony and Asynchrony|synchrony and asynchrony]], coordination is the work of synchronizing: it joins otherwise independent events, observations, transitions, or participants into a shared boundary such as a transaction, barrier, actor turn, consensus decision, or process step.

The [[Safety and Liveness|safety and liveness]] view explains the cost of coordination. Coordination often preserves safety by delaying, rejecting, or serializing work until enough information is available. Those choices may weaken liveness unless the system also supplies recovery, retry, failure detection, or partial synchrony assumptions that restore progress.

[[Progress Conditions]] make this tradeoff operational. A blocking coordination mechanism may allow one stalled participant to prevent others from finishing. Lock-free, wait-free, monotone, or commutative designs can reduce that dependency, but only when their assumptions and weaker guarantees fit the domain.

Coordination avoidance designs move work into structures where concurrent updates can be accepted without synchronously agreeing on one global order. [[CRDTs]] do this with inflationary state updates and least-upper-bound merge, or with commutative operations, when the domain can tolerate temporary divergence and the invariants are compatible with the data type. Probabilistic data structures can play a similar role when approximate answers are acceptable and their update or merge operations compose without central serialization.

The [[CALM Theorem|CALM theorem]] gives a sharper criterion for this choice: a problem has a consistent, coordination-free implementation exactly when it is monotone. A non-monotone problem requires coordination, or a model change that makes incompleteness, exclusion, reservation, or eventual repair explicit. [[Complete CALM]] extends the criterion to nondeterministic requirements and locates the coordination a requirement needs in its commitments. A requirement can permit several outcomes without needing coordination, as long as independently chosen outcomes can always be reconciled.

The tradeoff is not "ordered" versus "unordered" in general. It is choosing which distinctions must be preserved and which can be safely forgotten, merged, approximated, or made commutative. Those choices determine the [[Consistency Models|consistency model]], [[Isolation|isolation]] level, and weak-isolation patterns the system can honestly claim.

[[CRDTs]] make replicated state coherent by making the merge or operation algebra converge under concurrent updates. This removes the need for synchronous coordination for each update, but only for data types and invariants compatible with the CRDT's convergence semantics. Convergent state does not make every read safe: a query over CRDT state is coordination-free only if it is monotone.

In [[CQRS]], coordination often centers on consistency under asynchrony: propagating write-side commits to read-side projections while preserving the required ordering, idempotency, freshness, and recovery semantics.

[[Outbox]] and [[Event Sourcing|event sourcing]] are important because they couple accepted local state change to downstream coordination through durable material. An outbox commits publication responsibility with the local transition. Event sourcing can make the committed event history the shared basis for persistence, projection, and orchestration. In both cases, the consistency claim depends on avoiding an unprotected [[Dual-Write Problem|dual write]] between authoritative state and the effect that tells other observers to act.

The right mechanism depends on the failure boundaries, persistence choices, delivery semantics, and invariants involved.

## External References

- Peter Bailis, Alan Fekete, Michael J. Franklin, Ali Ghodsi, Joseph M. Hellerstein, and Ion Stoica, [Coordination Avoidance in Database Systems](https://www.vldb.org/pvldb/vol8/p185-bailis.pdf), PVLDB 8(3):185-196, 2014.
- Tom J. Ameloot, Frank Neven, and Jan Van den Bussche, [Relational Transducers for Declarative Networking](https://doi.org/10.1145/2450142.2450151), Journal of the ACM, 60(2):15, 2013.
- Joseph M. Hellerstein, [Complete CALM: A Unified Criterion for Coordination](https://arxiv.org/abs/2602.09435), arXiv:2602.09435, 2026.
