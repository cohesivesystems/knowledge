---
realm: Principles
kind: principle
created: 2026-06-28
updated: 2026-12-07
---

# CALM Theorem

The CALM theorem, "Consistency As Logical Monotonicity", relates the coordination requirements of a distributed computation to the monotonicity of the problem it solves. In the form given by Hellerstein and Alvaro:

> A problem has a consistent, coordination-free distributed implementation if and only if it is monotonic.

Each of the three terms has a technical meaning that differs from everyday usage:

- **Consistent** means outcome consistency: every execution produces the same result regardless of message ordering, delay, duplication, or how the input is distributed. This is [[Reduction, Evaluation, and Confluence|confluence]] of executions. It is not linearizability, serializability, or any other storage-level [[Consistency Models|consistency model]].
- **Coordination-free** has a precise meaning in each formal version of the result. In the transducer-network theorem, a network is coordination-free when, for every input, some distribution of that input lets the network produce the full output without reading any messages. Communication is then needed only to move data, not to establish agreement. Coordination-free does not mean communication-free.
- **Monotonic** is a semantic property of the problem: if $J \subseteq J'$, then $Q(J) \subseteq Q(J')$. Adding input never invalidates output already produced. Being expressible in a monotone language, such as positive Datalog, is a sufficient way to establish monotonicity, but it is not the definition.

## Why It Holds

**Sufficiency.** A monotone computation can emit each conclusion as soon as local evidence supports it. Later input can only add conclusions, never retract them. Participants therefore never need to wait for other participants before acting, and any delivery order eventually yields the same result.

**Necessity.** A coordination-free participant cannot tell whether more input is still in flight. It must eventually act on partial knowledge. If the problem is non-monotone, some later input can invalidate an output already emitted, and some execution produces a wrong result. Avoiding that requires establishing that the relevant input is complete, which is coordination.

Non-monotone computation depends on absence, negation, exclusion, exact counts or thresholds compared for equality, or globally current knowledge. A consistent realization of such a requirement needs coordination, a narrower ownership boundary, a reservation or escrow scheme, a pending or provisional state, or a weaker domain promise.

## Lineage

The result has a sequence of formulations, each with its own model and precise claim:

- **CALM conjecture (Hellerstein, 2010).** Proposed in the context of declarative networking and the Bloom language: monotone programs are exactly those with consistent, coordination-free implementations.
- **CALM theorem (Ameloot, Neven, and Van den Bussche, 2011; journal version 2013).** Proved for queries computed by [[Relational Transducer Networks|relational transducer networks]]. The monotone queries are exactly those computable by coordination-free networks. They are also exactly those computable by *oblivious* networks, whose nodes do not read the relations giving their own identity and the set of all nodes.
- **Weaker forms of monotonicity (Zinn, Green, and Ludäscher, 2012; Ameloot, Ketsman, Neven, and Zinn, 2014).** When nodes know something about how data is placed, more queries become coordination-free. Domain-distinct monotonicity under policy-aware placement and domain-disjoint monotonicity under domain-guided placement characterize the larger classes. Some non-monotone queries, such as win-move, become coordination-free under suitable placement.
- **Program analysis and lattices (Alvaro et al., 2011; Conway et al., 2012).** Bloom uses CALM analysis to locate *points of order* where a program needs coordination. Bloom^L extends monotonicity from sets to user-defined join semilattices with monotone functions between them, the same structure as state-based [[CRDTs]] and LVars.
- **Keeping CALM (Hellerstein and Alvaro, 2019; CACM 2020).** An expository account connecting CALM to coordination avoidance, CRDTs, and the [[CAP Theorem|CAP theorem]].
- **CRDT observation (Laddad et al., 2022).** CRDT convergence covers replica state, not reads. Monotonicity of the query over CRDT state is the test for coordination-free observation.
- **Beyond queries (Baccaert and Ketsman, 2023).** Extends the analysis from queries to more general distributed problems, with coordination-freedom defined as computability without knowledge of all participants.
- **[[Complete CALM]] (Hellerstein, 2026).** Restates CALM for partially ordered I/O specifications. It extends the criterion to nondeterministic specifications through *Lifted Monotonicity*, identifies coordination with *commitment*, and derives Complete CAP. Classical CALM becomes Functional CALM, the deterministic special case.

These results do not all define "coordination" in the same way. Statements should name the formulation they rely on.

## What CALM Does Not Say

- CALM does not say that non-monotone programs cannot be consistent. They can, with coordination.
- CALM does not contradict CAP. CAP concerns linearizable read/write registers; CALM concerns outcome consistency. Monotone programs remain available under partition because the consistency they promise is not linearizability.
- Monotonicity is relative to the declared orders on inputs and outputs. "At least $k$ votes" ordered by $\le$ is monotone, while "exactly $k$ votes" compared for equality is not. Choosing the orders is part of the model.
- Confluence is a safety property. Reaching the common result still requires delivery, [[Fairness|fairness]], and continued execution.

## In the Model

In Cohesive terms, CALM is the criterion for coordination avoidance:

- Monotone transitions, projections, and merge rules can be realized with asynchronous delivery and eventual convergence, without synchronous [[Coordination|coordination]].
- Non-monotone requirements need some mechanism that establishes completeness or exclusion before a decision is exposed.
- [[CRDTs]] are one realization family for monotone replicated state. CALM applies at the level of programs, queries, and observations, not only data types: a CRDT whose reads are non-monotone can still expose inconsistent results.
- [[Weak Isolation Patterns]] often work by making non-monotonicity explicit through versions, reservations, pending states, compensation, reconciliation, or scoped coordination.

CALM is therefore not a replacement for [[Consistency Models|consistency models]]. It explains when outcome consistency can be obtained without coordination, and when coordination or model redesign is required.

Like the [[Asynchronous Computability Theorem|asynchronous computability theorem]], CALM is a computability-oriented constraint on distributed design. CALM uses logical monotonicity to characterize when coordination can be avoided. ACT uses topology to characterize when wait-free tasks can be solved.

## Formal relations

- `constrains`: [[Coordination]] — Characterizes when monotone distributed conclusions can be derived without coordination and when non-monotone conclusions require coordination or model redesign.

## External References

- Joseph M. Hellerstein, [The Declarative Imperative: Experiences and Conjectures in Distributed Logic](https://doi.org/10.1145/1860702.1860704), SIGMOD Record, 39(1):5-19, 2010.
- Tom J. Ameloot, Frank Neven, and Jan Van den Bussche, [Relational Transducers for Declarative Networking](https://doi.org/10.1145/2450142.2450151), Journal of the ACM, 60(2):15, 2013. Conference version in PODS 2011. [arXiv](https://arxiv.org/abs/1012.2858)
- Daniel Zinn, Todd J. Green, and Bertram Ludäscher, [Win-Move is Coordination-Free (Sometimes)](https://doi.org/10.1145/2274576.2274588), ICDT 2012.
- Tom J. Ameloot, Bas Ketsman, Frank Neven, and Daniel Zinn, [Weaker Forms of Monotonicity for Declarative Networking: A More Fine-Grained Answer to the CALM-Conjecture](https://doi.org/10.1145/2809784), ACM Transactions on Database Systems, 40(4), 2016. Conference version in PODS 2014.
- Peter Alvaro, Neil Conway, Joseph M. Hellerstein, and William R. Marczak, [Consistency Analysis in Bloom: a CALM and Collected Approach](https://people.ucsc.edu/~palvaro/cidr11.pdf), CIDR 2011.
- Neil Conway, William R. Marczak, Peter Alvaro, Joseph M. Hellerstein, and David Maier, [Logic and Lattices for Distributed Programming](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2012/EECS-2012-167.html), SoCC 2012. Technical report UCB/EECS-2012-167.
- Joseph M. Hellerstein and Peter Alvaro, [Keeping CALM: When Distributed Consistency Is Easy](https://arxiv.org/abs/1901.01930), arXiv, 2019; Communications of the ACM, 63(9):72-81, 2020. [DOI](https://doi.org/10.1145/3369736)
- Shadaj Laddad, Conor Power, Mae Milano, Alvin Cheung, Natacha Crooks, and Joseph M. Hellerstein, [Keep CALM and CRDT On](https://arxiv.org/abs/2210.12605), PVLDB, 16(4):856-863, 2022.
- Tim Baccaert and Bas Ketsman, [Distributed Consistency Beyond Queries](https://doi.org/10.1145/3584372.3588657), PODS 2023.
- Joseph M. Hellerstein, [Complete CALM: A Unified Criterion for Coordination](https://arxiv.org/abs/2602.09435), arXiv:2602.09435, 2026.
