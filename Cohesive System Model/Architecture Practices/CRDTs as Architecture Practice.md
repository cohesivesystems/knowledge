---
realm: Architecture Practices
kind: architecture-practice
created: 2026-06-24
updated: 2026-12-07
---

# CRDTs as Architecture Practice

CRDTs are a distributed-systems practice for designing replicated state that can accept concurrent updates and converge without synchronous coordination for every update.

The technical semantics are captured by [[CRDTs]].

## Problem

CRDTs address the problem of coordination under partitions, replication, offline updates, and low-latency local writes.

## Cohesive Formulation

The practice moves part of the coordination problem into the algebra of the data type:

- State-based CRDTs converge by merge.
- Operation-based CRDTs converge by commutative operations under delivery assumptions.
- Queries over replicated state must be monotone, or their results must be marked provisional.
- Persistence and recovery must preserve causal metadata needed for convergence.
- Invariants must be compatible with the merge or operation algebra, or else require additional coordination.

## In the Model

CRDTs are suitable when the domain can tolerate temporary divergence and the intended state evolution can be modeled with monotonic merge or commutative updates.

The [[CALM Theorem|CALM theorem]] generalizes this practice beyond CRDT implementations: monotone application logic is the part of the system that can remain coordination-free.

The practice must cover reads as well as updates. Convergent replica state does not make every query safe. A query over CRDT state is coordination-free only when it is monotone in the updates received, and otherwise its result must be marked provisional or obtained through coordination. [[Complete CALM]] states this test exactly.


## Formal relations

- `bundles`: [[CRDTs]] — Adopts a convergent replicated data type and its merge, delivery, metadata, and coordination requirements as an architecture choice.
