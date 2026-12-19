---
realm: Realization Substrate
kind: realization-substrate
created: 2026-12-15
updated: 2026-12-15
status: draft
aliases:
  - STM
  - Transactional Memory
  - Memory Transactions
---

# Software Transactional Memory

Software Transactional Memory (STM) runs blocks of code that read and write shared memory as transactions: each block appears to execute atomically and in isolation from other transactions, and a conflicting block is aborted and re-executed instead of being guarded by locks.

STM is a concurrency-control mechanism for threads in one address space. Herlihy and Moss proposed transactional memory in hardware in 1993; Shavit and Touitou gave the first software design in 1995. For Cohesive, the important feature is that STM makes atomic state transitions over several shared locations composable, without exposing locks, lock order, or condition variables. It provides an in-memory [[Commit Boundaries|commit boundary]] with no durability.

## Programming Model

The Haskell formulation by Harris, Marlow, Peyton Jones, and Herlihy, *Composable Memory Transactions* (2005), is the clearest statement of the model. Transactional variables are accessed only inside the `STM` monad, and `atomically` runs a transaction as an I/O action:

```haskell
atomically :: STM a -> IO a
newTVar    :: a -> STM (TVar a)
readTVar   :: TVar a -> STM a
writeTVar  :: TVar a -> a -> STM ()
retry      :: STM a
orElse     :: STM a -> STM a -> STM a
```

Because the type system confines `TVar` access to `STM` and keeps `IO` out of it, a transaction cannot perform an irrevocable effect that an abort would have to undo. Non-transactional code cannot read or write transactional variables directly.

Two combinators make transactions compose beyond sequencing:

- **`retry`** abandons the current attempt and blocks the thread until some variable the transaction read is written by another thread. It replaces condition variables: a consumer waits by calling `retry` when a buffer is empty, and a producer wakes it simply by writing. Lost-wake-up bugs disappear because no explicit signal is needed.
- **`orElse`** tries its left alternative, and if that calls `retry`, discards the left alternative's effects and runs the right one. It is a nested transaction, so blocking operations can be composed as alternatives.

The paper states these laws, which make `STM` a monad with plus:

$$
\begin{aligned}
M_1 \mathbin{\mathsf{orElse}} (M_2 \mathbin{\mathsf{orElse}} M_3) &= (M_1 \mathbin{\mathsf{orElse}} M_2) \mathbin{\mathsf{orElse}} M_3 \\
\mathsf{retry} \mathbin{\mathsf{orElse}} M &= M \\
M \mathbin{\mathsf{orElse}} \mathsf{retry} &= M
\end{aligned}
$$

`orElse` is not commutative. The left alternative is always tried first, so choice is owned by the transaction's author. In [[Transactional Events|transactional events]], by contrast, `chooseEvt` is commutative and the choice is resolved by which partners are available.

Exceptions have abort semantics: a transaction that throws is discarded and the exception propagates, although its allocations are kept so that a variable carried by the exception does not dangle. Asynchronous exceptions discard the transaction log, which makes transactions kill-safe.

### Atomicity in the Semantics

The operational semantics gives transactions their own transition relation $\Rightarrow$ over a heap $\Theta$ and an allocation record $\Delta$. A whole transaction becomes one program step; the paper writes `atomic` for `atomically`:

$$
\frac{M;\ \Theta,\ \{\} \;\Rightarrow^{*}\; \mathsf{return}\ N;\ \Theta',\ \Delta'}
{\mathbb{P}[\mathsf{atomic}\ M];\ \Theta \;\longrightarrow\; \mathbb{P}[\mathsf{return}\ N];\ \Theta'}
\qquad
\frac{M;\ \Theta,\ \{\} \;\Rightarrow^{*}\; \mathsf{throw}\ N;\ \Theta',\ \Delta'}
{\mathbb{P}[\mathsf{atomic}\ M];\ \Theta \;\longrightarrow\; \mathbb{P}[\mathsf{throw}\ N];\ \Theta \cup \Delta'}
$$

Program steps of different threads interleave, but transaction steps cannot interleave with them. That is what “atomically” means in the semantics. There is no rule for a transaction that reduces to `retry`, so such a thread simply cannot take a step until another thread changes the heap. Implementations run transactions concurrently and must make the result indistinguishable from this specification.

## Implementation Families

STM implementations differ along a few axes. Each choice changes abort rates, progress guarantees, and overhead, and each must preserve the same atomicity claim:

- **Logging and validation.** Most STMs buffer writes in a per-transaction log and validate reads before commit; the 2005 Haskell implementation validates the log and then commits atomically. Others update memory in place and keep an undo log.
- **Conflict detection.** Detection can be eager, at access time, or lazy, at commit time. TL2 (Dice, Shalev, and Shavit) uses a global version clock with commit-time locks, so that reads can be validated cheaply against a version.
- **Progress.** Shavit and Touitou's design is lock-free for static transactions whose data set is known in advance. DSTM (Herlihy, Luchangco, Moir, and Scherer) supports dynamic data structures with obstruction freedom and pluggable *contention managers*. Lock-based designs such as TL2 are blocking but usually faster. See [[Progress Conditions|progress conditions]].
- **Multiversioning.** Clojure's refs use multiversion concurrency control. Every transaction reads a consistent snapshot as of its start, which gives snapshot isolation rather than serializability; `ensure` protects a ref that is read but not written against write skew, and `commute` allows commutative updates without conflict.
- **Hardware support.** Hardware transactional memory tracks read and write sets in the cache and aborts on conflicting coherence traffic. Capacity limits and spurious aborts mean that hardware transactions generally need a software or lock-based fallback path.

Cascaval et al.'s 2008 study, *Software Transactional Memory: Why Is It Only a Research Toy?*, found that instrumentation and logging overheads often erased STM's scalability advantage over locks in C-like languages. STM has seen most of its practical use in languages such as Haskell and Clojure, where immutable values keep transactional state small and explicit.

## Correctness Conditions

Database [[Isolation|isolation]] levels constrain only committed transactions. STM needs more, because a transaction that will abort still runs user code on what it read. If it observes an inconsistent state, it can loop, divide by zero, or follow a dangling pointer before validation catches it. The Haskell paper shows such a *zombie* transaction and handles it by validating whenever the scheduler switches to a thread in a transaction.

Guerraoui and Kapalka's **opacity** makes the requirement explicit:

- Committed transactions appear to take effect at a single point within their lifetimes, preserving real-time order.
- Aborted transactions have no visible effect.
- Every transaction, including live and aborted ones, observes a consistent state.

The first condition corresponds to strict serializability. The third is what separates STM correctness from database [[Isolation#Anomalies as Dependency Cycles|anomaly-based]] definitions.

A second question is how transactions interact with non-transactional accesses to the same memory. Under **weak atomicity**, transactions are isolated only from each other, so plain reads and writes can observe or corrupt transactional state. **Strong atomicity** also isolates transactions from non-transactional code. Blundell, Lewis, and Martin show that the choice changes program meaning, and the privatization idiom, in which a transaction makes data private and then accesses it without a transaction, is a standard source of bugs under weak atomicity. Haskell avoids the question by making `TVar` accessible only inside `STM`.

## Relation to Other Transactions

In the terms of [[Database Transactions#An Equational Theory for Transactions|the equational theory of transactions]], an STM transaction is all-or-nothing and isolated but not durable. It resembles $\langle\langle P\rangle_A\rangle_I$, with volatile memory as the store. A crash loses all state, so durability requires [[Write-Ahead Logging|logging]], [[Event Sourcing|event sourcing]], or another [[Persistence|persistence]] mechanism outside the transaction.

- **[[Database Transactions|Database transactions]]** add durability and usually offer a choice of isolation levels over persistent state. STM's participants are memory locations in one process, and its failure model is mostly crash-and-lose-everything.
- **[[Transactional Events|Transactional events]]** commit communications among threads rather than accesses to memory. Isolation rules out synchronous message passing inside an STM transaction, so a swap channel has no STM implementation, while transactional events can encode transactional shared memory.
- **[[Actor-Oriented Transactions|Actor-oriented transactions]]** span processes and storage. An actor's single-threaded turn gives per-actor serialization for free, and the transaction mechanism exists to coordinate several actors and persist the outcome.
- **Transactional boosting** (Herlihy and Koskinen) builds transactional objects from existing linearizable concurrent objects. It detects conflicts through abstract locks derived from operation commutativity rather than memory addresses, and undoes operations through their inverses. It is a step from memory-level to semantic conflicts, the same move that [[Invariant Confluence|invariant confluence]] makes for distributed coordination.

## Modeling Notes

- STM can realize the transition boundary of an in-memory [[Entity|entity]] or aggregate whose [[Invariant|invariant]] spans several shared variables. It replaces lock discipline with an atomicity claim, but the [[Invariant Scopes|invariant scope]] must still lie inside the transactional state.
- `retry` turns a waiting condition into a predicate over transactional state. It models a guarded transition that is enabled when its guard becomes true, rather than a notification protocol.
- Effects outside the store, such as sending a message, writing a log, or calling a service, cannot run inside a transaction. They are deferred to after commit, which is an in-process version of the [[Outbox|outbox]] problem.
- STM gives no protection across process or host boundaries. Once state is shared through a network, the same atomicity requires a database, [[Two-Phase Commit|two-phase commit]], [[Consensus|consensus]], or a [[Weak Isolation Patterns|weak isolation pattern]].
- Abort and retry behavior is part of the operational contract. Long transactions over hot variables can starve; a model should state the contention policy and whether progress is lock-free, obstruction-free, or blocking.

## Modeling Checks

- Which shared variables are transactional, and can any code access them outside a transaction?
- Does the claim require opacity, strict serializability, serializability, or only snapshot isolation?
- Can a transaction that will abort observe an inconsistent state, and what can it do while it runs?
- Which effects are kept out of transactions, and how are they performed after commit?
- What are the progress guarantee and contention policy, and can long transactions starve?
- What happens to transactional state on a process crash, and which mechanism provides durability if it is needed?

## Formal relations

- `may_realize`: [[Commit Boundaries]] — Commits writes to several shared memory locations atomically and in isolation within one process, with no durability across a crash.
- `may_realize`: [[Concurrency Control]] — Replaces explicit locking of shared memory with optimistic or lock-based conflict detection, abort, and re-execution under an atomicity guarantee.
- `distinguished_from`: [[Transactional Events]] — STM isolates transactions over shared memory and therefore excludes synchronous communication, whereas transactional events commit communications among threads that must synchronize together and are not isolated.

## External References

- Maurice Herlihy and J. Eliot B. Moss, [Transactional Memory: Architectural Support for Lock-Free Data Structures](https://doi.org/10.1145/165123.165164), ISCA 1993.
- Nir Shavit and Dan Touitou, [Software Transactional Memory](https://doi.org/10.1145/224964.224987), PODC 1995.
- Maurice Herlihy, Victor Luchangco, Mark Moir, and William N. Scherer III, [Software Transactional Memory for Dynamic-Sized Data Structures](https://doi.org/10.1145/872035.872048), PODC 2003.
- Tim Harris, Simon Marlow, Simon Peyton Jones, and Maurice Herlihy, [Composable Memory Transactions](https://doi.org/10.1145/1065944.1065952), PPoPP 2005.
- Colin Blundell, E. Christopher Lewis, and Milo M. K. Martin, [Subtleties of Transactional Memory Atomicity Semantics](https://doi.org/10.1109/L-CA.2006.18), IEEE Computer Architecture Letters, 2006.
- Dave Dice, Ori Shalev, and Nir Shavit, [Transactional Locking II](https://doi.org/10.1007/11864219_14), DISC 2006.
- Rachid Guerraoui and Michał Kapałka, [On the Correctness of Transactional Memory](https://doi.org/10.1145/1345206.1345233), PPoPP 2008.
- Maurice Herlihy and Eric Koskinen, [Transactional Boosting: A Methodology for Highly-Concurrent Transactional Objects](https://doi.org/10.1145/1345206.1345237), PPoPP 2008.
- Călin Caşcaval, Colin Blundell, Maged Michael, Harold W. Cain, Peng Wu, Stefanie Chiras, and Siddhartha Chatterjee, [Software Transactional Memory: Why Is It Only a Research Toy?](https://doi.org/10.1145/1400214.1400228), Communications of the ACM 51(11), 2008.
- Tim Harris, James Larus, and Ravi Rajwar, [Transactional Memory, 2nd edition](https://doi.org/10.2200/S00272ED1V01Y201006CAC011), Morgan & Claypool, 2010.
- Clojure, [Refs and Transactions](https://clojure.org/reference/refs).
