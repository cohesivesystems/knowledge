---
realm: Operational Concerns
kind: operational-concern
created: 2026-06-28
updated: 2026-12-11
---

# Isolation

Isolation describes what concurrent operations are allowed to observe of one another while they execute.

In the Cohesive model, isolation is boundary-relative. It may describe a database transaction, an entity transition boundary, an actor turn, a workflow step, a projection update, a read model, or another realization context. It answers: which concurrent effects are visible, hidden, delayed, rejected, serialized, or allowed to interleave?

Isolation is related to, but not identical with, [[Consistency Models|consistency models]]. A consistency model constrains which histories and observations are valid. Isolation describes how concurrent operations are separated or exposed while those histories are being produced.

## Isolation Levels and Anomalies

Common isolation levels include:

- **Read committed**, where reads avoid uncommitted writes but may observe different committed values over time.
- **Repeatable read**, where repeated reads of the same item remain stable within a transaction boundary, depending on the implementation.
- **Snapshot isolation**, where a transaction reads from a stable snapshot and usually commits only if write conflicts are acceptable.
- **Serializable isolation**, where concurrent transactions are equivalent to some serial execution.

Note that serializable isolation is not the same as [[Consistency Models|linearizability]]. Serializable isolation provides *some* legal serial order. Linearizability, or strict serializability for transactions, additionally preserves real-time order for non-overlapping operations.

Common anomalies include dirty reads, non-repeatable reads, phantoms, lost updates, read skew, and write skew. These names are useful only when the affected boundary is explicit.

Isolation-level names are not complete contracts. Products and APIs may use the same label while admitting different histories, detecting different conflicts, or making different guarantees for predicates, indexes, replicas, and read-only transactions. A model should define the observations and anomalies it permits rather than infer them from a configuration name.

Snapshot isolation illustrates the distinction. Reading from one stable snapshot prevents several fractured-read behaviors within that snapshot, and first-committer-wins checks can reject concurrent writes to the same item. Two transactions can still read the same predicate, update disjoint items, and jointly violate an invariant through write skew. Preventing that anomaly requires serializable execution, predicate or range conflict detection, an explicit invariant owner, or another coordination pattern at the actual [[Invariant Scopes|invariant scope]].

Serializable isolation should likewise state how the implementation detects or prevents cycles: locking, serialization validation, deterministic ordering, or another mechanism. The mechanism can affect aborts and progress while preserving the same serial-history safety claim. [[Consistency Models|Strict serializability]] adds real-time order to that serial history; it remains a stronger property than serializability alone.

## Anomalies as Dependency Cycles

The ANSI SQL definitions describe isolation levels as forbidden phenomena phrased over lock-based schedules. Berenson et al. showed that those phenomena are ambiguous and miss behaviors such as write skew under snapshot isolation. Adya, Liskov, and O'Neil instead define levels over a *direct serialization graph* of committed transactions. Its edges are write-write (`ww`), write-read (`wr`), and read-write anti-dependency (`rw`) relations between versions, and anomalies become forbidden graph shapes:

| Phenomenon | Shape | First forbidden by |
| --- | --- | --- |
| G0, write cycle | A cycle of `ww` edges | PL-1, read uncommitted |
| G1a, aborted read | A read of a version written by an aborted transaction | PL-2, read committed |
| G1b, intermediate read | A read of a non-final version of another transaction | PL-2, read committed |
| G1c, circular information flow | A cycle of `ww` and `wr` edges | PL-2, read committed |
| G-single, read skew | A cycle with exactly one `rw` edge | PL-2+ and snapshot isolation |
| G2-item, write skew | A cycle with one or more item `rw` edges | PL-2.99, repeatable read |
| G2, anti-dependency cycle | A cycle with one or more `rw` edges, including predicate anti-dependencies | PL-3, serializable |

The graph view is implementation-independent: it does not presume locks, versions, or timestamps, so locking, optimistic, and multiversion mechanisms can be compared against the same definitions. Later work offers equivalent vantage points:

- Cerone, Bernardi, and Gotsman axiomatize models with atomic visibility, such as read atomic, causal consistency, parallel snapshot isolation, snapshot isolation, and serializability, through visibility and arbitration relations over transactions.
- Crooks, Pu, Alvisi, and Clement give a client-centric definition in which each level is a condition on the database states that a client's reads could have observed. It needs no access to the system's internal dependency order.
- Biswas and Enea show that checking a history against read committed, read atomic, or causal consistency takes polynomial time. Checking snapshot isolation or serializability is NP-complete in general and becomes polynomial when the number of sessions is bounded.

**Robustness** turns the question around: given a fixed set of transaction programs, can a weaker level ever produce a non-serializable history for them? Fekete et al. characterize the dangerous structure for snapshot isolation as two consecutive `rw` edges in a static dependency graph. Serializable snapshot isolation (Cahill, Röhm, and Fekete) detects that structure at run time and aborts one participant. PostgreSQL's serializable level is realized this way. Robustness is the transaction-level analogue of asking whether an [[Invariant|invariant]] is preserved without coordination; see [[Invariant Confluence|invariant confluence]].

## Isolation and Entity Transitions

For an [[Entity|entity]], isolation is often realized by expected-version checks, actor serialization, compare-and-swap operations, locks, or transaction isolation in a storage system.

Isolation for an entity transition is not only about the target entity row or actor state. A transition often validates against additional [[Observation|observations]] or facts: related entities, policy state, capacity, inventory, account balances, read models, external facts, or environmental state.

Inside one RDBMS transaction, the transaction manager may control the visibility and stability of those reads according to the chosen isolation level. Outside that boundary, the observer may not have enough information to know whether related observations changed between reading them and accepting the transition.

Strong isolation can make a transition easier to reason about because the observer can validate against a coherent view of current state and related observations. Weak isolation can improve availability or throughput, but then the model must say which anomalies are acceptable and which patterns prevent invariant violations.

One weak-isolation pattern is to carry additional versioning information in the transition context: related entity versions, read-model positions, policy versions, inventory reservation versions, or causal metadata. The transition can then reject, retry, compensate, reserve, or accept based on whether those related observations are still valid enough for the invariant being protected.

The required isolation therefore follows from the observations and invariant being protected. Row-level serialization is insufficient for an invariant quantified over several rows, entities, partitions, relations, or an absence such as "no other active reservation exists." The model should identify the predicate and authority that make the invariant decidable, then select an isolation or weak-isolation protocol that preserves it.

## Relationship to ACID

In [[ACID]], isolation is one part of a transaction contract. Outside a single ACID boundary, isolation must be reconstructed with explicit [[Concurrency Control|concurrency control]], [[Coordination|coordination]], [[Ordering|ordering]], idempotency, compensation, reservations, escrow, or other [[Weak Isolation Patterns|weak isolation patterns]].

## Testing for Isolation Anomalies

Whether a realization delivers its claimed level is an empirical question. Jepsen's published analyses have repeatedly found production databases admitting anomalies that their documented level forbids. Two families of tools find such violations.

**Black-box history checkers** run a workload, record the client-observed history, and search for a dependency graph that violates the claimed level. They need workloads whose version order can be recovered from observations, such as unique written values or list-append objects whose reads reveal every prior append. Elle calls these properties recoverability and traceability.

- **Elle** (Kingsbury and Alvaro) infers `ww`, `wr`, and `rw` dependencies from list-append and register workloads and reports Adya anomalies with explanatory cycles. It is the checker behind Jepsen's transactional analyses.
- **Cobra** (Tan, Zhao, Mu, and Walfish) verifies serializability of key-value histories at scale by pruning polygraph constraints before handing them to a solver.
- **dbcop** (Biswas and Enea) implements their polynomial and bounded-session algorithms.
- **PolySI** (Huang et al.) and **Viper** (Zhang, Ji, Mu, and Tan) check snapshot isolation through polygraph encodings with sound and complete characterizations, and return counterexamples.
- **Plume** (Liu, Gu, Wei, and Basin) characterizes read committed, read atomic, and transactional causal consistency through fine-grained *transactional anomalous patterns*, and reports previously unknown isolation bugs in production databases.
- **IsoVista** (Gu et al.) packages these checkers as a black-box isolation-checking system with counterexample visualization.
- **AWDIT** (Møldrup and Pavlogiannis) checks read committed and read atomic in $O(n^{3/2})$ and causal consistency in $O(n \cdot k)$ for $n$ transactions and $k$ sessions. It also gives a conditional lower bound showing that this is essentially optimal for weak levels.

**DBMS testing with transaction oracles** generates concurrent SQL transactions and derives the expected outcome without trusting the system's own concurrency control. These tools target relational features, such as predicates, indexes, and multi-row statements, that key-value history checkers do not model.

- **DT2** (Cui, Dou, et al.) compares concurrent transaction outcomes across DBMSs that claim the same level.
- **TxCheck** (Jiang, Liu, Rigger, and Su) builds statement-level dependency graphs and replays the implied serial order without transactions as an oracle.
- **Troc** (Dou et al.) splits transactions into statements executed against their own database views to construct isolation oracles.
- **IsoRel** (Yang, Dou, et al.) instruments SQL statements to record the rows each one accessed, which extends black-box isolation checking to relational workloads.

A passing check is evidence for the histories exercised under the workloads, faults, and schedules that were actually run. It is not a proof. An isolation claim in a model should therefore name its [[Assurance and Evidence|evidence]]: the documented level, the anomaly profile observed, and the checker, workload, and fault injection used.

## Modeling Checks

- Which concurrent histories and observations are admitted at the declared boundary?
- Which anomalies are forbidden, tolerated, detected, or repaired?
- Does the guarantee cover point reads, predicates, ranges, indexes, replicas, and read-only transactions?
- Which invariant scope determines the required isolation?
- Does snapshot isolation permit write skew for that invariant?
- Is the claimed property serializability, strict serializability, linearizability of one object, or a weaker session guarantee?
- What abort, retry, blocking, and starvation behavior does the realization introduce?
- Which Adya phenomena does the claimed level forbid, and are the transaction programs robust under the level actually used?
- What evidence shows that the realization delivers the claimed level, and which checker, workload, and fault model produced it?

## External References

- Hal Berenson, Philip A. Bernstein, Jim Gray, Jim Melton, Elizabeth J. O'Neil, and Patrick E. O'Neil, [A Critique of ANSI SQL Isolation Levels](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-95-51.pdf), SIGMOD 1995.

- Atul Adya, Barbara Liskov, and Patrick O'Neil, [Generalized Isolation Level Definitions](https://doi.org/10.1109/ICDE.2000.839388), ICDE 2000.
- Atul Adya, Weak Consistency: A Generalized Theory and Optimistic Implementations for Distributed Transactions, PhD thesis, MIT, 1999.
- Alan Fekete, Dimitrios Liarokapis, Elizabeth O'Neil, Patrick O'Neil, and Dennis Shasha, [Making Snapshot Isolation Serializable](https://doi.org/10.1145/1071610.1071615), ACM Transactions on Database Systems, 30(2), 2005.
- Michael J. Cahill, Uwe Röhm, and Alan D. Fekete, [Serializable Isolation for Snapshot Databases](https://doi.org/10.1145/1376616.1376690), SIGMOD 2008.
- Dan R. K. Ports and Kevin Grittner, [Serializable Snapshot Isolation in PostgreSQL](https://arxiv.org/abs/1208.4179), PVLDB 5(12), 2012.
- Andrea Cerone, Giovanni Bernardi, and Alexey Gotsman, [A Framework for Transactional Consistency Models with Atomic Visibility](https://doi.org/10.4230/LIPIcs.CONCUR.2015.58), CONCUR 2015.
- Natacha Crooks, Youer Pu, Lorenzo Alvisi, and Allen Clement, [Seeing is Believing: A Client-Centric Specification of Database Isolation](https://doi.org/10.1145/3087801.3087802), PODC 2017.
- Ranadeep Biswas and Constantin Enea, [On the Complexity of Checking Transactional Consistency](https://doi.org/10.1145/3360591), OOPSLA 2019.
- Kyle Kingsbury and Peter Alvaro, [Elle: Inferring Isolation Anomalies from Experimental Observations](https://www.vldb.org/pvldb/vol14/p268-alvaro.pdf), PVLDB 14(3), 2020.
- Cheng Tan, Changgeng Zhao, Shuai Mu, and Michael Walfish, [Cobra: Making Transactional Key-Value Stores Verifiably Serializable](https://www.usenix.org/conference/osdi20/presentation/tan), OSDI 2020.
- Kaile Huang, Si Liu, Zhenge Chen, Hengfeng Wei, David Basin, Haixiang Li, and Anqun Pan, [Efficient Black-box Checking of Snapshot Isolation in Databases](https://arxiv.org/abs/2301.07313), PVLDB 16(6), 2023.
- Jian Zhang, Ye Ji, Shuai Mu, and Cheng Tan, [Viper: A Fast Snapshot Isolation Checker](https://doi.org/10.1145/3552326.3567492), EuroSys 2023.
- Ziyu Cui, Wensheng Dou, et al., [Differentially Testing Database Transactions for Fun and Profit](https://wsdou.github.io/papers/2022-ase-dt2.pdf), ASE 2022.
- Zu-Ming Jiang, Si Liu, Manuel Rigger, and Zhendong Su, [Detecting Transactional Bugs in Database Engines via Graph-Based Oracle Construction](https://www.usenix.org/conference/osdi23/presentation/jiang), OSDI 2023.
- Wensheng Dou et al., [Detecting Isolation Bugs via Transaction Oracle Construction](https://gaoyu-cn.github.io/paper/2023-icse-troc.pdf), ICSE 2023.
- Si Liu, Long Gu, Hengfeng Wei, and David Basin, [Plume: Efficient and Complete Black-Box Checking of Weak Isolation Levels](https://doi.org/10.1145/3689742), OOPSLA 2024.
- Long Gu, Si Liu, Tiancheng Xing, Hengfeng Wei, Yuxing Chen, and David Basin, [IsoVista: Black-Box Checking Database Isolation Guarantees](https://www.vldb.org/pvldb/vol17/p4325-liu.pdf), PVLDB 17(12), 2024.
- Lasse Møldrup and Andreas Pavlogiannis, [AWDIT: An Optimal Weak Database Isolation Tester](https://arxiv.org/abs/2504.06975), PLDI 2025.
- Rui Yang, Ziyu Cui, Wensheng Dou, et al., [Detecting Isolation Anomalies in Relational DBMSs](https://doi.org/10.1145/3728953), ISSTA 2025.
- [Jepsen analyses](https://jepsen.io/analyses).
