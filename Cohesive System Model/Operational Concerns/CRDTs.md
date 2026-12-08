---
realm: Operational Concerns
kind: operational-concern
created: 2026-06-24
updated: 2026-12-07
aliases:
  - conflict-free replicated data types
  - convergent replicated data types
---

# CRDTs

CRDTs, conflict-free replicated data types, are replicated data types designed so that replicas can accept updates independently and still converge, without synchronous coordination for each update.

The earlier terminology distinguishes two families:

- **Convergent replicated data types**, or CvRDTs, are state-based. Replica states form a join-semilattice. Local updates are inflationary: they only move a state upward in the lattice order. Merge computes the least upper bound, so it is associative, commutative, and idempotent. Replicas can therefore exchange whole states in any order, with duplication, and still converge.
- **Commutative replicated data types**, or CmRDTs, are operation-based. Updates are broadcast as operations, and concurrent operations commute. Convergence assumes a delivery layer that delivers every operation exactly once to every replica, usually in causal order.

Shapiro et al. show that each family can emulate the other. **Delta-state CRDTs** are a later middle ground: replicas ship small delta-states produced by delta-mutators rather than whole states or raw operations, keeping the state-based tolerance for duplication and reordering at lower bandwidth.

In both families, the data type carries part of the coordination semantics. Instead of resolving arbitrary conflicts after the fact, the type is designed so that concurrent updates have a deterministic convergence rule.

## Guarantee

The guarantee CRDTs provide is **strong eventual consistency**:

- **Eventual delivery.** An update delivered at one correct replica is eventually delivered at every correct replica.
- **Strong convergence.** Correct replicas that have delivered the same set of updates have equivalent state.
- **Termination.** Every method execution terminates.

Strong convergence is a safety property about replica state. It does not say how long delivery takes, and it says nothing about what clients may conclude from a read.

## Convergence Is Not Consistent Observation

CRDT guarantees cover the replicated state, not the queries applied to it. A read whose result can be contradicted by later updates exposes an inconsistent conclusion even though the replicas converge:

- Reading the current membership of a two-phase set, *added minus removed*, can report an element that a later removal deletes.
- Testing whether a grow-only counter has reached a threshold is monotone when `false` means "not yet", so that `false` precedes `true` in the output order. It is non-monotone when `false` is a final answer compared for equality, because a later update can turn it into `true`.

Laddad et al. use the [[CALM Theorem|CALM theorem]] to state the test: a query over CRDT state can run without coordination when it is monotone in the updates received. [[Complete CALM]] makes this exact. The runs of the composite of query and state are consistent if and only if the composite is monotone. It concludes that semilattice join laws are neither sufficient nor necessary for consistent observation. They are not sufficient because a non-monotone query over a semilattice state is unsafe. They are not necessary because convergence requires only monotonicity, not a least upper bound.

The same limit applies to invariants. A CRDT cannot by itself maintain a non-monotone invariant, such as a non-negative balance or a uniqueness constraint, across concurrent updates. Those require coordination, escrow, reservations, bounded counters, or a different design.

## When to Use CRDTs

CRDTs are useful when:

- Replicas must accept updates while disconnected or partitioned.
- Low-latency local writes matter more than immediate global agreement.
- The domain operation can be modeled with inflationary state updates or commutative operations.
- Observers can tolerate temporary divergence while replicas converge, and their queries are monotone or explicitly provisional.

CRDTs do not remove consistency concerns. They move some consistency requirements into the algebra of the data type and into the delivery, persistence, and metadata rules around it.

## Operational Requirements

- Merge or operation semantics must be deterministic.
- Required causal, reliable, or exactly-once effects must be stated at the correct [[Boundaries|boundary]].
- Metadata such as versions, dots, vector clocks, causal contexts, tombstones, or replica identifiers may be part of the replicated state.
- Compaction, retention, and garbage collection must preserve convergence.
- Queries over CRDT state must be checked for monotonicity, or their results must be marked provisional.
- Invariants that are not monotone may still require coordination, escrow, reservations, or a different design.

## In the Model

In the Cohesive System Model, a CRDT is a coordination-avoidance strategy for replicated state: it makes replicated state coherent without [[Coordination|coordination]] in the narrow sense of commitments or agreement. It can realize a projection, cache, collaborative object, replicated aggregate, presence set, counter, register, map, graph, or other structure whose update algebra preserves convergence.

Persistence for CRDTs must preserve enough state, operation history, delta history, or causal metadata for replicas to recover and continue converging. Persisting only the visible value may be insufficient if convergence depends on hidden metadata.

CRDT convergence is not the same as immediate consistency. At a given observation boundary, two observers may see different values until updates propagate and merge. The model must make that staleness, ordering, and convergence boundary explicit.

## External References

- Marc Shapiro, Nuno Preguiça, Carlos Baquero, and Marek Zawirski, [A comprehensive study of Convergent and Commutative Replicated Data Types](https://inria.hal.science/inria-00555588/en/), INRIA Research Report 7506, January 2011. [PDF](https://inria.hal.science/inria-00555588v1/document)
- Marc Shapiro, Nuno Preguiça, Carlos Baquero, and Marek Zawirski, [Conflict-free Replicated Data Types](https://inria.hal.science/hal-00932836v1/document), SSS 2011.
- Paulo Sérgio Almeida, Ali Shoker, and Carlos Baquero, [Delta State Replicated Data Types](https://arxiv.org/abs/1603.01529), Journal of Parallel and Distributed Computing, 111:162-173, 2018.
- Nuno Preguiça, Carlos Baquero, and Marc Shapiro, [Conflict-free Replicated Data Types](https://arxiv.org/abs/1805.06358), arXiv, 2018.
- Shadaj Laddad, Conor Power, Mae Milano, Alvin Cheung, Natacha Crooks, and Joseph M. Hellerstein, [Keep CALM and CRDT On](https://arxiv.org/abs/2210.12605), PVLDB, 16(4):856-863, 2022.
- Joseph M. Hellerstein, [Complete CALM: A Unified Criterion for Coordination](https://arxiv.org/abs/2602.09435), arXiv:2602.09435, 2026.
