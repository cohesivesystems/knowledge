---
realm: Realization Substrate
kind: realization-substrate
created: 2026-12-11
updated: 2026-12-11
status: draft
aliases:
  - Actor Transactions
  - Orleans Transactions
  - Actor-Oriented Database Transactions
---

# Actor-Oriented Transactions

Actor-Oriented Transactions are ACID transactions over the state of several actors, executed by the actor runtime itself and persisted through pluggable storage that offers only per-object conditional writes.

They are a kind of [[Database Transactions|database transaction]], but the database is assembled differently. No storage engine owns a shared log, lock table, or transaction manager. The [[Actor Systems|actor system]] supplies the transaction manager, and each actor's durable transaction state lives in that actor's own storage record. Microsoft Orleans is the principal public example; its designers describe Orleans with ACID transactions as an *actor-oriented database* system.

## Why a Separate Entry

A conventional database transaction relies on one engine for concurrency control, logging, and recovery. Orleans transactions are layered above storage instead:

- **Storage contributes almost nothing transactional.** The storage interface needs only a highly available store with conditional writes guarded by an ETag check. Azure Table storage, blob stores, key-value stores, document stores, and SQL databases all qualify. The store never sees a multi-object transaction.
- **Durable transaction state is decentralized.** Prepare records and commit records are written into each participating actor's own storage record. There is no shared log, central sequencer, or separately deployed transaction-manager service.
- **The participants are actors.** Locks, versions, and working copies attach to actor activations, which the runtime may place, deactivate, and reactivate on any server. In rare failure cases two activations of the same actor can exist at once.
- **Storage latency dominates.** A cloud-storage write takes tens of milliseconds, so a textbook two-phase locking and [[Two-Phase Commit|two-phase commit]] design that held locks across two storage writes would cap a hot actor at roughly 25 transactions per second.

These features make the mechanism's guarantees depend on actor placement, activation, and storage semantics in ways that a database-engine transaction does not. Treating them as a generic database transaction would hide where atomicity, isolation, and durability are actually established.

## Mechanism

The design in Orleans, as described by Eldeeb et al. (PVLDB 2024), combines two-phase locking for serializable [[Isolation|isolation]] with two-phase commit for atomicity:

- **Transactional state.** An actor opts in by declaring transactional state. The state is read and written only through synchronous `PerformRead` and `PerformUpdate` functions, and the runtime keeps deep-copied working versions so that it can roll back. The actor is the unit of access: touching any part of its transactional state counts as reading or writing all of it.
- **Transaction scope.** Methods are tagged with a transaction option such as `Create`, `Join`, or `CreateOrJoin`. The transaction commits when the method that created it returns without an exception. A hidden transaction context travels with every call and accumulates the read set, write set, and versions seen. A caller must await its callees, or updates could escape the context; the runtime detects such orphaned calls and aborts.
- **Concurrency control.** Locks are taken at actor granularity. While a transaction holds an actor's lock, only calls belonging to that transaction run there.
- **Commit.** A per-server transaction agent designates one participant actor as the transaction manager for that transaction. The other participants validate that they still hold the lock and the transaction's writes, persist a prepare record carrying the writes and the manager's identity, and report to the manager. The manager persists a commit record listing every participant, so it can finish notifying them after a failure. A single-actor transaction commits with one round instead of two.
- **Read-only participants also write.** Because two activations of one actor can briefly coexist, even a read-only participant persists a prepare record so that the ETag check proves it read the latest version.

Two techniques keep locks from being held across cloud-storage latency:

- **Distributed early lock release.** Each participant releases the transaction's locks at the start of phase one, before its prepare record is durable. Later transactions may then read uncommitted writes, so each records a *commit dependency* and can commit only after the transactions it depends on commit. Asynchronous prepare and commit writes can be batched, which yields a distributed form of group commit.
- **Reconnaissance queries.** Before acquiring locks, the runtime may run the transaction once in a lock-free, repeatable-read dry run against committed versions and discard its writes. The dry run activates the actors in the read set, so their state is loaded from storage before any lock is held. It also reveals the participant set, so locks can then be acquired in a fixed order, which avoids most deadlocks.

## Boundary of the Guarantee

- Atomicity and isolation cover only state declared as transactional and accessed through the transactional-state interface. Other actor fields, non-transactional persistence, and external effects are outside the [[Commit Boundaries|commit boundary]].
- Transactional methods are expected to have no side effects beyond transactional state, so that aborts roll back cleanly. Orleans does not enforce this; it is programmer discipline. Messages to brokers, HTTP calls, and other effects still need an [[Outbox|outbox]], idempotency, or compensation.
- Early lock release admits cascading aborts. Because locks are released only after the transaction has finished executing, program failures and deadlocks can no longer cause them; server failures still can. Outcomes can also be ambiguous to the caller: the documentation distinguishes a definite abort, which is safe to retry, from an unknown outcome that may still commit.
- Locks are volatile. If an activation fails before prepare, the transaction loses its locks and in-flight writes. Validation at prepare time, and aborting when the transaction context has seen two versions of one actor, prevent a false commit.
- [[Durability]] is exactly the durability of the configured storage provider for prepare and commit records. Its replication, region scope, and conditional-write semantics are part of the transaction contract.
- Deadlock avoidance through ordered locking is best effort. When the participant set changes between the reconnaissance run and the real run, timeouts remain the fallback; see [[Deadlock and Livelock|deadlock and livelock]].

## Modeling Notes

Actor-oriented transactions are a realization option when an [[Invariant|invariant]] spans several actor-hosted [[Entity|entities]] and a [[Weak Isolation Patterns|weak isolation pattern]] would be more complex than the invariant warrants. They do not change the semantic model. The entities, their transition boundaries, and the invariant scope are stated first; the transaction is evidence that a multi-entity transition commits atomically and serializably at a declared storage boundary.

The design also illustrates a general realization pattern: transactions can be rebuilt above stores that offer only single-object conditional writes. Percolator did this over Bigtable's single-row transactions. Such layered designs should state which component holds locks, where the commit point is durably recorded, what the store's conditional write actually guarantees, and how stale or duplicated participants are fenced.

## Formal relations

- `refines`: [[Database Transactions]] — Specializes database transactions to a transaction manager distributed across actor activations, with prepare and commit records persisted per actor in pluggable storage that offers only ETag-conditional writes.
- `may_realize`: [[ACID]] — Provides serializable, atomic, durable multi-actor transactions over declared transactional state when the storage provider's conditional writes and durability hold and methods confine effects to that state.
- `may_realize`: [[Commit Boundaries]] — Establishes one commit boundary across participating actors, recorded by the commit record of the actor chosen as transaction manager.

## External References

- Tamer Eldeeb, Sebastian Burckhardt, Reuben Bond, Asaf Cidon, Junfeng Yang, and Philip A. Bernstein, [Cloud Actor-Oriented Database Transactions in Orleans](https://vldb.org/pvldb/vol17/p3720-eldeeb.pdf), PVLDB 17(12):3720-3730, 2024.
- Tamer Eldeeb and Philip A. Bernstein, [Transactions for Distributed Actors in the Cloud](https://www.microsoft.com/en-us/research/publication/transactions-distributed-actors-cloud-2/), Microsoft Research Technical Report MSR-TR-2016-1001, 2016.
- Microsoft, [Orleans transactions](https://learn.microsoft.com/en-us/dotnet/orleans/grains/transactions), product documentation.
- Daniel Peng and Frank Dabek, [Large-scale Incremental Processing Using Distributed Transactions and Notifications](https://research.google/pubs/large-scale-incremental-processing-using-distributed-transactions-and-notifications/), OSDI 2010.
