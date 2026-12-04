---
realm: Operational Concerns
kind: operational-concern
created: 2026-06-28
updated: 2026-12-03
---

# Safety and Liveness

Safety and Liveness separate two kinds of operational property of a distributed system.

**Safety** says that nothing bad happens. A safety violation is witnessed by a finite history prefix: an invalid transition commits, two replicas decide different values, an invariant is broken, a duplicate non-idempotent effect occurs, or an observer sees a history the model forbids.

**Liveness** says that something good eventually happens. A liveness property is about progress: a request eventually returns, a command is eventually accepted or rejected, a message is eventually delivered, a replica eventually catches up, a process eventually recovers, or a consensus instance eventually decides.

These properties are complementary but can be in tension. A system can preserve safety by refusing to act. A system can claim liveness by postponing correctness to an unbounded future. Useful operational concerns must therefore say both what is forbidden and what progress is promised under which failure, timing, retry, recovery, and fairness assumptions.

A [[Metastability|metastable]] system can preserve safety while remaining trapped in a non-progressing or low-progress regime. Its liveness claim must include the load, capacity, feedback, and intervention assumptions under which the system can return to useful operation.

## Temporal Formulation

Safety and liveness are properties of runs: infinite sequences of states $\sigma = s_0 \to s_1 \to \cdots$ of a [[State Machines|state machine]]. Write $\sigma[0..n]$ for the finite prefix of length $n + 1$.

- A property $S$ is a **safety property** when every run that violates it has a finite prefix that no continuation can repair: if $\sigma \notin S$, then for some $n$, no run beginning with $\sigma[0..n]$ is in $S$.
- A property $L$ is a **liveness property** when no finite prefix rules it out: every finite prefix can be extended to some run in $L$.

Alpern and Schneider showed that every property is the intersection of a safety property and a liveness property. In topological terms, safety properties are the closed sets of runs and liveness properties are the dense sets. The admitted runs and the properties that classify them form another instance of [[Element-Predicate Duality|element-predicate duality]], with properties as the predicates.

The eventually ($\mathbf{F}$) and always ($\mathbf{G}$) operators of [[Temporal Logic#Linear Temporal Logic|linear temporal logic]] express the common forms:

| Formula | Class | Reading |
| --- | --- | --- |
| $\mathbf{G}\,P$ | safety | $P$ always holds; an [[Invariant\|invariant]] |
| $\mathbf{G}(P \rightarrow \mathbf{G}\,P)$ | safety | once $P$ holds it keeps holding, such as a committed decision |
| $\mathbf{F}\,P$ | liveness | $P$ eventually holds, such as termination |
| $\mathbf{G}(P \rightarrow \mathbf{F}\,Q)$ | liveness | every $P$ is eventually followed by $Q$, such as request and response |
| $\mathbf{G}\,\mathbf{F}\,P$ | liveness | $P$ holds infinitely often |
| $\mathbf{F}\,\mathbf{G}\,P$ | liveness | $P$ eventually holds forever, such as convergence |

Liveness claims usually hold only under [[Fairness|fairness]] assumptions, which exclude runs in which an action is postponed forever. For an action $A$, with $\mathit{enabled}_A$ true where $A$ can be taken and $\mathit{taken}_A$ true where it is taken:

$$
\begin{aligned}
\mathrm{WF}(A) &\equiv \mathbf{F}\,\mathbf{G}\,\mathit{enabled}_A \;\rightarrow\; \mathbf{G}\,\mathbf{F}\,\mathit{taken}_A \\
\mathrm{SF}(A) &\equiv \mathbf{G}\,\mathbf{F}\,\mathit{enabled}_A \;\rightarrow\; \mathbf{G}\,\mathbf{F}\,\mathit{taken}_A
\end{aligned}
$$

Weak fairness requires progress for an action that becomes continuously enabled; strong fairness requires progress for an action that is enabled infinitely often, even intermittently. A liveness claim then takes the form $\text{fairness} \rightarrow \text{liveness}$: for example, under weak fairness of the reply action, every request is eventually answered. Fairness assumptions are themselves liveness properties, so they never excuse a safety violation.

## Distributed Tension

In distributed systems, uncertainty makes the safety/liveness split unavoidable. A slow participant may be crashed, partitioned, overloaded, paused, or merely delayed. If the system proceeds without enough information, it may violate safety. If it waits for information that may never arrive, it may violate liveness.

[[Coordination]] is often the mechanism used to preserve safety under uncertainty. [[Recovery]], retry, failure detection, leader election, quorum availability, and partial synchrony assumptions are often the mechanisms used to regain liveness.

[[Consistency Models]] are primarily safety properties over histories: they constrain which observations and results are allowed. Availability, termination, delivery, recovery, and eventual convergence are liveness or progress properties. A complete operational claim usually needs both.

[[Progress Conditions]] refine liveness claims by saying who is guaranteed to complete: every participant, some participant, or only a participant that eventually runs without interference. This distinction matters when a system uses locks, retries, actors, quorum protocols, consensus, or coordination avoidance.

## Evidence Boundaries

Safety and liveness claims have different observational and proof obligations. One valid finite counterexample is sufficient to refute a safety property whose forbidden behavior it witnesses. A finite execution with no observed violation generally cannot establish that the safety property holds for all admitted executions; the observation may also be incomplete, sampled, or unable to see the relevant effect.

Liveness cannot usually be established by observing that selected executions completed. Its claim ranges over admitted executions and depends on progress, scheduling, fairness, timing, workload, failure, and recovery assumptions. A bounded deadline property can be refuted by a sufficiently complete late execution, but establishing it universally still requires evidence covering the modeled behavior and assumptions.

[[Assurance and Evidence|Assurance assessments]] must therefore distinguish a refuted claim from one that remains unknown because the history, observation mapping, or assumptions are incomplete. Model checking, deductive proof, conformance testing, and runtime observation support different boundaries; success in one does not silently widen the claim to the others.

## Consensus

[[Consensus]] exposes the split directly:

- Agreement, validity, and integrity are safety properties.
- Termination is a liveness property.

The FLP result shows that deterministic consensus cannot guarantee termination in a fully asynchronous system with even one crash failure. Consensus protocols therefore preserve safety under broad uncertainty, while their liveness depends on additional assumptions such as partial synchrony, quorums of live participants, randomized progress, reliable storage, or eventually accurate failure detection.

The [[Asynchronous Computability Theorem|asynchronous computability theorem]] gives a complementary wait-free account in the read/write model. It represents configurations topologically and shows that, for consensus, the required progress condition would demand a structure-preserving map that does not exist.

This is the perspective behind indulgent consensus. The **Alpha** abstraction captures the safety part of a family of consensus algorithms, while **Omega**-style eventual leadership or failure-detection assumptions supply the progress side once the environment becomes sufficiently well behaved.

## CAP

The [[CAP Theorem|CAP theorem]] is a safety/liveness tradeoff under network partition. In the CAP formulation, consistency is a safety property for a shared object, availability is a liveness property for requests to non-failing nodes, and partition tolerance is the failure condition under which the tradeoff is forced.

This is why the slogan "choose two" is misleading. In the presence of a partition, preserving linearizable consistency may require refusing or delaying operations, weakening availability. Preserving availability may require serving responses that cannot be guaranteed linearizable. The theorem is about behavior under failure, not a general taxonomy of databases.

## External References

- Amir Pnueli, [The Temporal Logic of Programs](https://doi.org/10.1109/SFCS.1977.32), *18th Annual Symposium on Foundations of Computer Science*, 1977.
- Bowen Alpern and Fred B. Schneider, [Defining Liveness](https://www.cs.cornell.edu/fbs/publications/DefLiveness.pdf), Information Processing Letters, 21(4):181-185, October 1985.
- Michael J. Fischer, Nancy A. Lynch, and Michael S. Paterson, [Impossibility of Distributed Consensus with One Faulty Process](https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf), Journal of the ACM, 32(2):374-382, April 1985.
- Maurice Herlihy and Nir Shavit, [The Topological Structure of Asynchronous Computability](https://cs.brown.edu/people/mph/HerlihyS99/p858-herlihy.pdf), Journal of the ACM, 46(6):858-923, November 1999.
- Rachid Guerraoui and Michel Raynal, [The Alpha of Indulgent Consensus](https://doi.org/10.1093/comjnl/bxl046), The Computer Journal, 50(1):53-67, January 2007.
- Leo Gorodinski, [The Asynchronous Computability Theorem](https://www.gorodinski.com/The-Asynchronous-Computability-Theorem-3188cf7881f980d9b170dfbb0780a971), 2019.
