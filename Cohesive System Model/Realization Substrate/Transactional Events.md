---
realm: Realization Substrate
kind: realization-substrate
created: 2026-12-15
updated: 2026-12-15
status: draft
aliases:
  - Transactional Event
  - CML Transactional Events
  - Concurrent ML Transactional Events
---

# Transactional Events

Transactional Events extend Concurrent ML's first-class synchronous events with sequential composition, so that one synchronization can perform several communications with other threads and either all of them happen or none does.

Kevin Donnelly and Matthew Fluet introduced them in 2006 as a Haskell library, and Laura Effinger-Dean, Matthew Kehrt, and Dan Grossman later brought them to ML with mutable references. They are a language-level mechanism for one address space. Their interest for Cohesive is that they make an [[Interaction|interaction]] protocol of several steps commit as a unit. A multi-party exchange then becomes an abstract value that callers can choose among without seeing its internal steps.

## Concurrent ML Events

Concurrent ML (CML), designed by John Reppy, provides synchronous channels and first-class *events*. An event describes a potential communication but does nothing until a thread synchronizes on it with `sync`. Combinators build larger events from smaller ones:

- `sendEvt` and `recvEvt` describe a rendezvous on a channel.
- `choose` offers alternatives and commits to whichever becomes enabled.
- `wrap` post-processes a result, and `guard` computes an event at synchronization time.
- `withNack` supplies an event that becomes enabled if the alternative is not chosen.

Because events are abstract values that can still take part in selective communication, CML resolves the usual tension between abstraction and choice.

The limitation is that every CML event has exactly one **commit point**. A protocol $c_1; \dots; c_n$ must designate one communication $c_i$ as the point at which it is chosen over its alternatives. The steps before it go in a `guard` and the steps after it in a `wrap`. Those steps run outside the choice and must succeed independently. Reppy's expressiveness result follows from this: given CML's combinators and an $n$-way rendezvous primitive, no event value implements an $(n+1)$-way rendezvous. Guarded receive is a smaller example. A receiver cannot accept a message only if it satisfies a predicate, because once the receive happens the sender has completed and cannot be returned to waiting.

## The Transactional Event Monad

Transactional events add one combinator, `thenEvt`, the monadic bind of the event type:

```haskell
sync      :: Evt a -> IO a
thenEvt   :: Evt a -> (a -> Evt b) -> Evt b   -- (>>=)
alwaysEvt :: a -> Evt a                       -- return
chooseEvt :: Evt a -> Evt a -> Evt a          -- mplus
neverEvt  :: Evt a                            -- mzero
newSChan  :: Evt (SChan a)
sendEvt   :: SChan a -> a -> Evt ()
recvEvt   :: SChan a -> Evt a
```

The event ``ev `thenEvt` f`` tentatively synchronizes on `ev` with result $r$, then on `f r`. If the two cannot complete in sequence, the composite cannot complete. `chooseEvt` commits only to an alternative that can complete. Writing $\mathbin{>\!\!>\!=}$ for `thenEvt` and $+$ for `chooseEvt`, the event type is a monad with plus. Donnelly and Fluet state these laws for always, never, and choice:

$$
\begin{aligned}
\mathsf{always}\,x \mathbin{>\!\!>\!=} f &= f\,x &
m \mathbin{>\!\!>\!=} \mathsf{always} &= m \\
\mathsf{never} \mathbin{>\!\!>\!=} f &= \mathsf{never} &
m \mathbin{>\!\!>\!=} (\lambda\_.\,\mathsf{never}) &= \mathsf{never} \\
m + \mathsf{never} = \mathsf{never} + m &= m &
m + n &= n + m
\end{aligned}
$$

The last law is a commitment, not a convenience. Which alternative synchronizes depends on which partners are available, so choice is commutative.

### Synchronization as One Atomic Step

The semantics has three levels: pure evaluation, synchronous evaluation $\rightsquigarrow$ of a group of synchronizing events, and concurrent evaluation of threads. Synchronous steps include the rendezvous rule, which turns a matched send and receive in two threads into `alwaysEvt` results:

$$
\{\langle\theta_1, M_1[\mathsf{sendEvt}\,\kappa\,e]\rangle,\ \langle\theta_2, M_2[\mathsf{recvEvt}\,\kappa]\rangle\}
\;\rightsquigarrow\;
\{\langle\theta_1, M_1[\mathsf{alwaysEvt}\,()]\rangle,\ \langle\theta_2, M_2[\mathsf{alwaysEvt}\,e]\rangle\}
$$

A group of threads synchronizes when their events can jointly reduce to `alwaysEvt` results, and the whole reduction counts as one silent step of the program:

$$
\frac{
\{\langle\theta_1, e_1\rangle, \dots, \langle\theta_k, e_k\rangle\}
\;\rightsquigarrow^{*}\;
\{\langle\theta_1, \mathsf{alwaysEvt}\,e'_1\rangle, \dots, \langle\theta_k, \mathsf{alwaysEvt}\,e'_k\rangle\}
}{
T \uplus \{\langle\theta_i, M_i[\mathsf{sync}\,e_i]\rangle\}_{i \le k}
\;\xrightarrow{\;\epsilon\;}\;
T \uplus \{\langle\theta_i, M_i[\mathsf{unitIO}\,e'_i]\rangle\}_{i \le k}
}
$$

Synchronous steps of different groups cannot interleave, so each synchronization is atomic and has no observable effect if it fails. It is not *isolated*. A synchronization succeeds only by merging with its communication partners, and all of them commit or none do. Donnelly and Fluet give two equivalent readings: an abortable transaction over a dynamically formed group of threads, or a nondeterministic search that backtracks on `never`, uncaught exceptions, and unmatched communications.

## Expressiveness

Several abstractions that CML cannot package as events become short transactional events:

- **Guarded receive** changes only the receiver. A receive that fails its predicate is undone together with the sender's send.

  ```haskell
  grecvEvt :: (a -> Bool) -> SChan a -> Evt a
  grecvEvt g ch = do { x <- recvEvt ch; if g x then return x else neverEvt }
  ```

- **Three-way rendezvous.** A triple-swap channel lets exactly three threads exchange values. Each participant chooses between acting as a client, which sends its value with a fresh reply channel and awaits the other two values, and acting as a leader, which receives from two clients and replies to both. Because the client's two communications commit together, no single commit point is needed. This shows that transactional events built on $n$-way rendezvous implement $(n+1)$-way rendezvous abstractly. They are strictly more expressive than CML and can express barriers.
- **Encodings.** CML events, with `wrap` and `guard` placing I/O actions before and after a transactional core, and transactional shared memory in the style of STM both embed in transactional events.

## The Cost: Synchronization Is NP-Hard

The extra expressiveness has a price. In the JFP version, Donnelly and Fluet encode Boolean satisfiability in two ways. The first uses three threads with no `chooseEvt`: the matching of senders to receivers on a shared channel chooses the variable assignment. The second uses one thread with no communication: `chooseEvt` chooses it. Deciding whether a group of events can synchronize is therefore NP-hard when communication matching is involved and also when choice is involved. Any implementation must search.

Single-communication events, which correspond to CML, still synchronize efficiently. The authors advise keeping transactional events short and confining them to disjoint channels. In system terms, the mechanism moves coordination cost from protocol code into a runtime search whose worst case grows exponentially in the number of choices and possible matchings.

## Effects, Exceptions, and Mutation

A tentative synchronization must have no irrevocable effects. In Haskell, the type system keeps I/O outside `Evt`. Uncaught synchronous exceptions inside a synchronization behave like `neverEvt`, so the synchronization blocks rather than committing a partial protocol. An asynchronous exception aborts the whole synchronization, as if it had been raised just before the synchronization began.

ML allows mutation inside functional interfaces, so Effinger-Dean, Kehrt, and Grossman give transactional events a semantics for references and nested synchronization. Each search branch works on its own first-class heap, and other threads' interleavings are considered only at sends and receives. This keeps the search tractable while letting abstractions that cache or memoize internally be used inside events. They prove the high-level nondeterministic semantics equivalent to a low-level search semantics in Coq. Their implementation, in the OCaml runtime, can also stop failed branches that would otherwise run forever. A follow-up on programming idioms reports that CML's `wrap`, `guard`, and abort-action idioms do not carry over directly, and that client-server protocols need care.

## Relation to Other Transactions

[[Database Transactions#An Equational Theory for Transactions|The equational theory of transactions]] separates all-or-nothing, isolated, and durable actions. A transactional-event synchronization is all-or-nothing across a group of threads that is chosen dynamically. It is deliberately not isolated, since its partners must synchronize at the same moment. It is not durable, because nothing survives a process crash. That combination differs from the other transaction mechanisms in the graph:

- **[[Software Transactional Memory|Software transactional memory]]** gives isolated, all-or-nothing access to shared memory. Isolation rules out synchronous message passing inside a transaction, so a swap channel has no STM implementation.
- **[[Database Transactions|Database transactions]]** and [[Actor-Oriented Transactions|actor-oriented transactions]] give isolation and durability for state. Their participant set comes from the data a transaction touches, and they commit through logs or [[Two-Phase Commit|two-phase commit]].
- **Transactional events** commit a set of *communications*. The group of participants and the outcome are decided together by search, without a coordinator, a vote, or a failure model.
- **Reagents** (Turon) combine CML-style message passing with isolated updates of shared state into a single atomic composition, aimed at fine-grained concurrent data structures.
- **[[BIP Algebra of Connectors|BIP connectors]]** declare atomic multiparty interactions statically, as typed connectors among component ports, instead of discovering them by search at synchronization time.

## Modeling Notes

- Transactional events can realize a [[Commit Boundaries|commit boundary]] around several [[Interaction|interactions]] when every participant runs in one runtime and address space. They are evidence that an [[Interaction Protocols|interaction protocol]] commits as a unit, not that a [[Business Transactions|business transaction]] has completed.
- `chooseEvt` resolves a choice by joint feasibility: an alternative is taken only if partners exist that let it complete. No single participant owns that decision, which bears on [[Nondeterminism and Choice#Choice Ownership|choice ownership]].
- In [[Process Calculi|process-calculus]] terms, a synchronization is an atomic multiway rendezvous. A model that relies on it should say so, because standard CCS and π-calculus rendezvous are two-party.
- Lowering a protocol that uses transactional events onto distributed infrastructure removes the shared runtime search. The same all-or-nothing outcome then needs [[Two-Phase Commit|two-phase commit]], [[Consensus|consensus]], or a compensating protocol such as a [[Sagas|saga]], each with a [[Failure Models|failure model]] that the original abstraction never had.

## Modeling Checks

- Which communications must commit together, and are all participants inside one runtime?
- Which participant, if any, owns each choice, or is the choice resolved by joint feasibility?
- What effects can occur during a tentative synchronization, and how are they kept revocable?
- Is the synchronization's search cost bounded by short events, few choices, and disjoint channels?
- What does an uncaught exception inside a synchronization mean: block, abort, or commit?
- When the protocol is distributed, which mechanism replaces atomic synchronization, and under which failure model?

## Formal relations

- `may_realize`: [[Commit Boundaries]] — Commits a group of synchronous communications across threads all-or-nothing within one runtime, with no durability or failure model beyond that process.
- `may_realize`: [[Interaction Protocols]] — Packages a multi-step, multi-party exchange as one abstract event that commits completely or not at all and can take part in selective choice.
- `distinguished_from`: [[Database Transactions]] — Both are all-or-nothing, but transactional events commit communications among simultaneously synchronizing threads without isolation or durability, whereas database transactions isolate and persist state.

## External References

- John H. Reppy, [CML: A Higher-Order Concurrent Language](https://doi.org/10.1145/113445.113470), PLDI 1991.
- John H. Reppy, *Concurrent Programming in ML*, Cambridge University Press, 1999.
- Kevin Donnelly and Matthew Fluet, [Transactional Events](https://doi.org/10.1145/1159803.1159821), ICFP 2006. [PDF](https://www.cs.cornell.edu/people/fluet/research/tx-events/ICFP06/icfp06.pdf)
- Kevin Donnelly and Matthew Fluet, [Transactional Events](https://doi.org/10.1017/S0956796808006916), Journal of Functional Programming 18(5-6):649-706, 2008.
- Laura Effinger-Dean, Matthew Kehrt, and Dan Grossman, [Transactional Events for ML](https://doi.org/10.1145/1411203.1411222), ICFP 2008.
- Matthew Kehrt, Laura Effinger-Dean, Michael Schmitz, and Dan Grossman, [Programming Idioms for Transactional Events](https://doi.org/10.4204/EPTCS.17.4), PLACES 2009, EPTCS 17, 2010.
- Tim Harris, Simon Marlow, Simon Peyton Jones, and Maurice Herlihy, [Composable Memory Transactions](https://doi.org/10.1145/1065944.1065952), PPoPP 2005.
- Aaron Turon, [Reagents: Expressing and Composing Fine-grained Concurrency](https://doi.org/10.1145/2254064.2254084), PLDI 2012.
