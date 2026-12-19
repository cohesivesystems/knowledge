---
realm: Realization Substrate
kind: realization-substrate
created: 2026-08-01
updated: 2026-12-15
status: draft
aliases:
  - Database Transaction
  - RDBMS Transaction
  - DB Transaction
---

# Database Transactions

Database Transactions are bounded units of database work whose covered operations commit or abort according to a transaction manager's contract.

A database transaction is a realization mechanism, not the semantic work itself. It may realize an atomic [[Commit Boundaries|commit boundary]], an [[ACID]] contract, and a selected [[Isolation|isolation]] level for reads and writes controlled by one database or a declared set of participating resource managers. Its guarantees do not extend to an HTTP reply, broker publication, workflow continuation, external API, human decision, or other effect merely because that effect was initiated while the transaction was open.

A [[Business Transactions|business transaction]] instead names domain work whose acceptance, rejection, compensation, or completion matters to the business. One business transaction may contain several database transactions and other commitments over a much longer period. The two boundaries coincide only when the whole business outcome and every effect required for that outcome are covered by the database transaction.

## Transaction Notions across Realms

The word *transaction* names different things in different realms. Keeping them apart prevents a mechanism's guarantee from being read as a domain outcome:

| Realm | Entry | What it names |
| --- | --- | --- |
| System graph | [[Business Transactions]] | Domain work whose acceptance, completion, or compensation matters to the business. |
| Operational concerns | [[Commit Boundaries]], [[ACID]], [[Isolation]], [[Durability]], [[Two-Phase Commit]] | Scoped guarantees: what commits together, what concurrent work may observe, what survives failure, and how participants agree. |
| Realization substrate | Database transactions | A transaction manager's mechanism for one database or a declared set of resource managers. |
| Realization substrate | [[Actor-Oriented Transactions]] | A transaction manager distributed across actors and layered over pluggable storage that offers only per-object conditional writes. |
| Realization substrate | [[Software Transactional Memory]] | Atomic, isolated transactions over shared memory in one process, without durability. |
| Realization substrate | [[Transactional Events]] | An all-or-nothing synchronization of several message-passing communications among threads in one runtime, without isolation or durability. |
| Architecture practices | [[Weak Isolation Patterns]], [[Sagas]], [[Transactional Outbox]], [[Transactional Inbox]] | Bundled choices for preserving invariants and effects when one transaction boundary cannot cover the work. |

## Contract and Boundary

A database-transaction model should state:

- Which reads, writes, constraints, tables, partitions, databases, and resource managers are covered.
- What commit, abort, rollback, savepoint, and ambiguous-outcome states mean.
- Which concurrent histories the selected isolation level permits.
- Which [[Invariant|invariants]] are enforced by the database and which remain application obligations.
- Which failure modes committed state survives and how [[Write-Ahead Logging|write-ahead logging]], replication, redo, undo, or another [[Recovery|recovery]] mechanism provides that [[Durability|durability]].
- Which effects remain outside the transaction boundary and require an [[Outbox|outbox]], [[Transactional Inbox|transactional inbox]], [[Two-Phase Commit|two-phase commit]], idempotency, compensation, or reconciliation.

The label “ACID transaction” is not a complete contract by itself. Isolation levels admit different histories, consistency depends on declared constraints and correct transaction logic, and durability is relative to a stated failure model. A nested transaction or savepoint may provide local rollback without providing an independently durable commit.

Isolation claims should also be treated as testable rather than assumed. Products have shipped isolation levels that admit anomalies their names forbid; [[Isolation#Testing for Isolation Anomalies|black-box isolation checkers]] infer dependency graphs from observed histories and report the anomalies they find.

## An Equational Theory for Transactions

Andrew P. Black, Vincent Cremet, Rachid Guerraoui, and Martin Odersky's [*An Equational Theory for Transactions*](https://chara.epfl.ch/~cremet/publications/fsttcs03.pdf) (FSTTCS 2003) separates the system-provided transaction guarantees into three bracket operators that can be nested independently. It is a small [[Process Calculi|process calculus]] whose meaning is given by equations rather than by a machine.

### Syntax

Pre-processes are built from primitive actions, three transaction brackets, sequential, parallel, and non-deterministic composition, and a failure operator:

$$
\begin{aligned}
P, Q \;::=\;\; & a \mid \mathsf{skip} && \text{primitive action, null action} \\
\mid\;\; & \langle P \rangle_A && \text{all-or-nothing: executed completely or not at all} \\
\mid\;\; & \langle P \rangle_I && \text{isolated: parallel runs equal some serial run} \\
\mid\;\; & \langle P \rangle_D && \text{durable: once complete, not undone by failure} \\
\mid\;\; & P \mathbin{;} Q \;\mid\; P \parallel Q \;\mid\; P + Q && \text{sequence, parallel, choice} \\
\mid\;\; & \mathsf{crash}(P) && \text{one or more crash/recoveries during } P
\end{aligned}
$$

A single failure event is the abbreviation ${\downarrow\!\uparrow} \equiv \mathsf{crash}(\mathsf{skip})$. A crash erases the volatile memory of the enclosing action and reinitializes it from durable backup, and brackets delimit its scope: a failure inside an action does not escape to affect outer actions.

Well-formedness restricts parallel composition to *interleavable* processes, those built at the outermost level from isolated actions. Isolation brackets therefore define the grain of interleaving. Because $\mathsf{crash}(P)$ is not interleavable, $\langle P\rangle_I \parallel \langle Q\rangle_I \parallel {\downarrow\!\uparrow}$ is not a process: a failure is not one more isolated participant to be serialized against the others.

Consistency has no bracket. It is a meta-property of *locally consistent sequences* of primitive actions, supplied by the programmer. A classical transaction also has no bracket of its own, because it is the nesting

$$
\langle\langle\langle P \rangle_A \rangle_D \rangle_I .
$$

### Selected Axioms

Equivalence is the smallest congruence containing the axioms. Alongside structural laws, choice distributes over every operator, including $\langle P + Q\rangle_k = \langle P\rangle_k + \langle Q\rangle_k$ for $k \in \{A, D, I\}$, and $\langle \mathsf{skip}\rangle_k = \mathsf{skip}$.

Isolation is a single interleaving law: two isolated prefixes in parallel behave as one of the two serial orders.

$$
\langle P\rangle_I \mathbin{;} P' \parallel \langle Q\rangle_I \mathbin{;} Q'
\;=\;
\langle P\rangle_I \mathbin{;} (P' \parallel \langle Q\rangle_I \mathbin{;} Q')
\;+\;
\langle Q\rangle_I \mathbin{;} (Q' \parallel \langle P\rangle_I \mathbin{;} P')
$$

The brackets differ in how a later failure reaches back over completed work:

$$
\begin{aligned}
a \mathbin{;} {\downarrow\!\uparrow} &= {\downarrow\!\uparrow} \mathbin{;} a \;+\; {\downarrow\!\uparrow} && \text{a primitive action may be lost} \\
\langle P\rangle_A \mathbin{;} {\downarrow\!\uparrow} &= {\downarrow\!\uparrow} \mathbin{;} \langle P\rangle_A \;+\; {\downarrow\!\uparrow} && \text{an A-action is kept whole or lost whole} \\
\langle P\rangle_D \mathbin{;} {\downarrow\!\uparrow} &= {\downarrow\!\uparrow} \mathbin{;} \langle P\rangle_D && \text{a completed D-action survives} \\
\langle P\rangle_I \mathbin{;} {\downarrow\!\uparrow} &= P \mathbin{;} {\downarrow\!\uparrow} && \text{isolation is moot once nothing runs in parallel}
\end{aligned}
$$

and in how a failure at the start of an action is treated:

$$
\langle {\downarrow\!\uparrow} \mathbin{;} P\rangle_A = \mathsf{skip}
\qquad
\langle {\downarrow\!\uparrow} \mathbin{;} P\rangle_D = \langle P\rangle_D
\qquad
\langle {\downarrow\!\uparrow} \mathbin{;} P\rangle_I = \langle P\rangle_I
$$

A failure that has been rewritten to the front of an all-or-nothing action aborts it, because the action's work may have been only partial. Failures during an action propagate according to the bracket:

$$
\begin{aligned}
\mathsf{crash}(P \mathbin{;} Q) &= \mathsf{crash}(P) \mathbin{;} \mathsf{crash}(Q) &
\mathsf{crash}(\mathsf{crash}(P)) &= \mathsf{crash}(P) \\
\mathsf{crash}(\langle P\rangle_A) &= {\downarrow\!\uparrow} \mathbin{;} \langle P\rangle_A \;+\; {\downarrow\!\uparrow} &
\mathsf{crash}(\langle P\rangle_D) &= {\downarrow\!\uparrow} \mathbin{;} \langle \mathsf{crash}(P)\rangle_D \\
\mathsf{crash}(\langle P\rangle_I) &= \mathsf{crash}(P) &
\mathsf{crash}(a) &= {\downarrow\!\uparrow} \mathbin{;} a \;+\; {\downarrow\!\uparrow}
\end{aligned}
$$

The $+\,{\downarrow\!\uparrow}$ alternatives encode the price of atomicity: when failure makes *all* impossible, the only safe answer is *nothing*, and implementations exploit the same equivalence to abort transactions that could have committed, as optimistic concurrency control does.

### Results

The axioms orient into a rewriting system. Every well-formed process has a unique *canonical form*: a choice among alternatives, each an optional leading failure followed by a sequence of primitive actions in nested brackets, with no parallel composition and no embedded failures. Canonical forms are the proof principle: to show a property of a concurrent, failure-prone process, show it of its canonical form instead.

The second theorem is consistency preservation: the canonical form of a locally consistent process is locally consistent. This is the folklore contract behind the “C” in ACID, made precise. If each transaction preserves consistency when run alone and completely, the system preserves consistency despite concurrency and failure.

### Modeling Consequences

The theory makes the ACID properties separately nameable, which is what Cohesive needs when comparing mechanisms that offer only some of them:

- Different realization mechanisms correspond to different bracket nestings. Camelot's recoverable virtual memory, which the paper discusses, offered all-or-nothing transactions with and without durability and left isolation to a separate mechanism.
- Bracket order and scope are meaningful because the laws differ per bracket. A durable action resists later failures and an all-or-nothing action does not; a failure at the start of an action aborts an all-or-nothing action but is absorbed by isolated and durable ones.
- Isolation in the calculus means serializability. The weaker levels in [[Isolation]] are not expressible as brackets and need history-based definitions instead.
- The calculus models failure as crash and recovery of volatile state inside a scope. It does not model replication, message loss, partition, or ambiguous commit outcomes. Those belong to the declared [[Failure Models|failure model]] of a realization.

## Formal relations

- `may_realize`: [[Commit Boundaries]] — A database transaction can provide one atomic commit-or-abort boundary for operations controlled by its participating resource managers.
- `may_realize`: [[ACID]] — A database transaction can supply an ACID contract when its declared isolation, invariant, recovery, and failure assumptions satisfy that contract.
- `may_realize`: [[Business Transactions]] — A database transaction can realize a business transaction only when the entire domain outcome and its required effects fit within the same database-controlled boundary; otherwise it realizes only a local part.

## External References

- Andrew P. Black, Vincent Cremet, Rachid Guerraoui, and Martin Odersky, [An Equational Theory for Transactions](https://chara.epfl.ch/~cremet/publications/fsttcs03.pdf), FSTTCS 2003, LNCS 2914. Extended version: EPFL Technical Report IC/2003/26.
- Theo Haerder and Andreas Reuter, Principles of Transaction-Oriented Database Recovery, ACM Computing Surveys, 15(4):287-317, 1983.
- Philip A. Bernstein, Vassos Hadzilacos, and Nathan Goodman, Concurrency Control and Recovery in Database Systems, Addison-Wesley, 1987.
