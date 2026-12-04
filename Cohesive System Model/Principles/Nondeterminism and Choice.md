---
realm: Principles
kind: principle
created: 2026-07-15
updated: 2026-11-19
status: draft
aliases:
  - Non-determinism and Choice
  - Computational Nondeterminism
  - Unbounded Nondeterminism
---

# Nondeterminism and Choice

Nondeterminism describes a model in which one context admits more than one possible continuation. Choice describes how, where, or by whom that multiplicity is resolved.

A deterministic step is a function:

$$\mathit{step} : \mathsf{Context} \to \mathsf{Outcome}$$

A nondeterministic step is more generally a relation or set-valued function:

$$\mathit{step} : \mathsf{Context} \to \mathcal{P}(\mathsf{Outcome})$$

equivalently, a relation $\mathit{step} \subseteq \mathsf{Context} \times \mathsf{Outcome}$.

This distinction is model-relative. A lower-level deterministic system can appear nondeterministic when hidden state, scheduling, physical detail, or environmental input is abstracted away. Conversely, a specification can intentionally leave several implementations or outcomes admissible even when a realization eventually selects one deterministically.

## Sources of Nondeterminism

- **Semantic nondeterminism**: the domain permits several valid outcomes.
- **Underspecification**: an abstract model leaves a decision to later refinement or [[Realization|realization]].
- **External nondeterminism**: an environment or exogenous [[Event|event]] determines which continuation is available.
- **Internal choice**: a component, [[Policy|policy]], or authorized [[Observer|observer]] selects among alternatives.
- **Concurrency and scheduling nondeterminism**: independent occurrences can be selected, ordered, observed, or committed differently.
- **Failure nondeterminism**: delay, loss, duplication, crash, partition, retry, and recovery admit alternative executions.
- **Probabilistic branching**: outcomes are assigned a probability measure rather than represented only as an unweighted set. This is quantitative branching rather than nondeterminism in the strict sense; see below.
- **Accidental realization nondeterminism**: a race, unstable iteration order, hidden shared state, or other substrate detail introduces behavior not licensed by the semantic model.

Not every operational difference is semantically nondeterministic. If two schedules commute, converge, or remain observationally equivalent at the declared [[Boundaries|boundary]], their internal difference may be intentionally hidden.

## Computational Representations

In programming-language semantics, a nondeterministic computation can be represented by a type constructor or monad $M$:

$$
\begin{aligned}
\mathit{pure} &: A \to M\,A \\
\mathit{bind} &: M\,A \to (A \to M\,B) \to M\,B
\end{aligned}
$$

Different choices of $M$ preserve different distinctions:

| Structure | Interpretation |
| --- | --- |
| $\mathsf{Maybe}\,A$ | zero or one result; partiality or failure rather than general nondeterminism |
| $\mathsf{List}\,A$ | an ordered enumeration of zero or more results, preserving duplicate answers |
| $\mathcal{P}(A)$, a powerset | extensional possibilities with order and multiplicity forgotten |
| $\mathsf{Multiset}\,A$ | alternatives with multiplicity but without presentation order |
| a distribution monad | discrete probabilistic branching |
| the Giry monad | probability measures over measurable spaces; Kleisli arrows act as probability kernels |
| a lazy stream or logic monad | potentially infinite search with an explicit enumeration and fairness strategy |
| a free choice effect | unresolved choice syntax interpreted later by a handler |

For a list, $[\,]$ represents no answer, $[a]$ one answer, and $[a,b]$ two enumerated answers. List bind uses concatenation and therefore exposes search order and multiplicity. A list is not an extensional set: $[a,b] \neq [b,a]$ and $[a,a] \neq [a]$, whereas $\{a,b\} = \{b,a\}$ and $\{a,a\} = \{a\}$.

This matters for [[Relational and Logic Programming|relational and logic programming]]. A relation or set of satisfying substitutions can provide the denotation, while a list or stream provides an operational enumeration of answers. The enumeration additionally carries search order, duplicate proofs, fairness, and termination behavior.

Probability and ordinary nondeterminism should also remain distinct. A set states which outcomes are possible. A probability measure assigns quantitative mass. Systems such as Markov decision processes combine both: in each state, a policy or scheduler resolves the nondeterministic choice of action, and the environment then resolves a probabilistic transition. Their semantics must state how those two forms of branching interact.

That interaction is not free. The powerset monad and the distribution monad do not compose through a distributive law, so "a set of distributions" and "a distribution over sets" cannot simply be stacked as one monad. A standard repair is to use convex sets of distributions, which close the possible outcomes under probabilistic mixing; see Varacca and Winskel. A model that mixes probability and nondeterminism should therefore state which combination it uses, typically by saying whether choices are resolved before, after, or independently of probabilistic outcomes.

## Choice Algebra

A computation with choice often provides:

$$
\begin{aligned}
\mathit{failure} &: M\,A \\
\mathit{choice} &: M\,A \times M\,A \to M\,A
\end{aligned}
$$

The laws of $\mathit{choice}$ determine what the model remembers:

- **Associativity** says grouping alternatives does not matter.
- **Commutativity** says presentation order does not matter.
- **Idempotence** says offering the same alternative twice adds nothing.
- **Identity** says choosing against failure changes nothing.

List append is associative with an identity, but it is not commutative or idempotent. Set union satisfies all four laws. Multiset union is associative and commutative but not idempotent. A nondeterminism monad also relates choice to sequencing. Writing $\oplus$ for $\mathit{choice}$ and $\gg\!=$ for $\mathit{bind}$, the usual laws are:

$$
\begin{aligned}
\mathit{failure} \gg\!= k &= \mathit{failure} && \text{left zero} \\
(m \oplus n) \gg\!= k &= (m \gg\!= k) \oplus (n \gg\!= k) && \text{left distribution} \\
m \gg\!= (\lambda x.\, k\,x \oplus h\,x) &= (m \gg\!= k) \oplus (m \gg\!= h) && \text{right distribution}
\end{aligned}
$$

Lists satisfy left zero and left distribution but not right distribution. For example, $[1,2] \gg\!= (\lambda x.\, [x] \mathbin{+\!\!+} [10x])$ is $[1,10,2,20]$, while $([1,2] \gg\!= \lambda x.\,[x]) \mathbin{+\!\!+} ([1,2] \gg\!= \lambda x.\,[10x])$ is $[1,2,10,20]$. Sets and multisets satisfy right distribution because their choice is commutative. This example shows how right distribution can change the observable enumeration order of list results.

Monad associativity says that sequencing can be rebracketed coherently; it does not imply that independent computations commute or that divergent evaluation paths are confluent.

## Choice Ownership

A choice point should state who or what resolves it:

- **External choice** is resolved by an input or interaction with the environment. In CSP this is written $P \mathbin{\square} Q$: the environment's first offered event selects the branch.
- **Internal choice** is resolved by the process or component. In CSP this is written $P \sqcap Q$: the process commits without consulting the environment, so a correct environment must cope with either branch.
- **Policy choice** is resolved by a declared decision rule.
- **Authority choice** is resolved by a role whose decision is accepted as counting.
- **Joint choice** is resolved through negotiation, voting, [[Consensus|consensus]], or another protocol.
- **Randomized choice** is resolved by a probability mechanism.
- **Scheduler choice** selects among enabled occurrences in an execution.
- **Unresolved choice** remains abstract for a later refinement.

Angelic and demonic nondeterminism describe reasoning interpretations rather than physical sources of choice. Angelic reasoning asks whether some permitted branch succeeds. Demonic reasoning requires a guarantee to hold across every permitted branch. [[Safety and Liveness|Safety]] properties normally quantify over all admissible branches; progress properties additionally depend on [[Fairness|fairness]].

## Uncertainty

Nondeterminism and [[Uncertainty|uncertainty]] both use sets of possibilities but describe different multiplicities:

- Nondeterminism is multiplicity in what may happen next.
- Uncertainty is multiplicity in which current or prior state an observer considers possible.

For state space $S$, a nondeterministic transition has the form $S \to \mathcal{P}(S)$, while an observer's information state is a subset $K \subseteq S$. An unobserved nondeterministic transition can enlarge uncertainty. A later [[Observation|observation]] can restrict the possible-state set without changing the transition relation itself.

A probability distribution can likewise represent either stochastic behavior in the system or an observer's degree of belief about hidden state. The representation alone does not determine whether the probability is aleatory or epistemic; the model must state its interpretation and boundary.

## Actor Reception-Order Indeterminacy

The [[Actor Model|actor model]] literature uses **reception-order indeterminacy** for the fact that concurrently sent messages do not determine one global next state or one universal arrival order. Local transport, runtime [[Arbitration|arbitration]], and [[Scheduling|scheduling]] establish the order in which a receiving actor interprets messages, and different reception orders can affect future behavior.

This is still representable as a family of possible behaviors, but its source is distributed order formation rather than an explicit choice expression in one global state machine. [[Actor Systems|Actor systems]] can reduce the observable impact of this indeterminacy when handlers commute, are quasi-commutative, or form confluent paths. When order remains semantically visible, the model needs explicit ordering, concurrency control, consensus, conflict representation, or domain-level acceptance of several outcomes.

## Fairness and Unbounded Nondeterminism

[[Scheduling]] resolves enabled work one occurrence at a time. [[Fairness]] constrains complete schedules by excluding indefinite postponement under stated assumptions. A fair service may guarantee eventual response without supplying a finite response bound.

König's lemma exposes the semantic issue. A finitely branching tree with arbitrarily long finite branches has an infinite branch. Therefore, if an ordinary finitely branching computation tree contains every execution prefix and every branch terminates, the whole tree is finite and has a uniform depth bound.

Unbounded nondeterminism permits every finite delay while excluding the infinite starvation path as unfair:

$$
\{\, \mathit{go}^{n} ; \mathit{stop} \mid n \in \mathbb{N} \,\} \quad \text{admitted}, \qquad \mathit{go}^{\omega} \quad \text{excluded by the fairness condition}
$$

The tension has a history. Dijkstra argued that unbounded nondeterminism cannot be implemented, because the weakest-precondition semantics of guarded commands requires continuity, and continuity fails once a terminating program may take arbitrarily many steps without any bound. Clinger's actor semantics instead admits unbounded nondeterminism by taking fair reception of messages as a primitive guarantee of the computational model. Apt and Plotkin showed that countable nondeterminism, such as the random assignment $x := ?$ of an arbitrary natural number, has a well-defined semantics, but its fixed points need iteration beyond $\omega$ and are not continuous. Here, random assignment denotes nondeterministic selection of an arbitrary natural number, with no probability distribution specified. Unbounded nondeterminism and fairness are closely related: a fair scheduler can simulate random assignment, and random assignment can implement fair scheduling.

Fairness is therefore a property of admissible complete executions, not something determined by a finite prefix alone. Claims about unbounded nondeterminism concern interactive or relational behavior under fairness assumptions; they should not be silently restated as claims about computing a new ordinary single-valued function.

## Confluence and Consistency

[[Reduction, Evaluation, and Confluence|Confluence]] asks whether different permitted paths can later join. [[Consistency Models|Consistency models]] ask whether the histories exposed to observers are legal. These are related but distinct:

- A confluent computation may hide schedule differences by reaching one normal form or observational equivalence class.
- A non-confluent computation can still be correct when the specification admits several outcomes.
- A consistency model may allow several histories while constraining real-time, program-order, causal, session, or convergence relationships among them.
- [[Consensus]] can reduce distributed multiplicity to one agreed value or log position, while [[Authority|authority]] explains why that decision counts for the governed boundary.

A realization may narrow permitted nondeterminism through refinement, but it must not introduce outcomes forbidden by the abstract model or rely on a fairness, probability, or ordering assumption that the model did not declare.

## Modeling Checks

- What are the possible continuations from this context?
- Is the multiplicity semantic, environmental, epistemic, probabilistic, scheduled, or accidental?
- Who or what resolves the choice?
- Which algebraic distinctions among alternatives matter?
- Which observers can distinguish the resulting paths?
- Does correctness quantify over every branch, some branch, or fair branches?
- Must the decision be recorded for replay, audit, or recovery?
- Do different paths commute, converge, or remain observably different?
- Which choices may a realization remove, and which new choices would violate refinement?

## External References

- Eugenio Moggi, [Notions of Computation and Monads](https://doi.org/10.1016/0890-5401(91)90052-4), *Information and Computation* 93(1):55-92, 1991.
- Michèle Giry, [A Categorical Approach to Probability Theory](https://doi.org/10.1007/BFb0092872), in *Categorical Aspects of Topology and Analysis*, Lecture Notes in Mathematics 915, pp. 68-85, 1982.
- Carl Hewitt, [Actor Model of Computation: Scalable Robust Information Systems](https://arxiv.org/abs/1008.1459), 2010.
- Nissim Francez, [Fairness](https://doi.org/10.1007/978-1-4612-4886-6), Springer, 1986.
- Edsger W. Dijkstra, "Guarded Commands, Nondeterminacy and Formal Derivation of Programs", *Communications of the ACM* 18(8):453-457, 1975.
- Edsger W. Dijkstra, *A Discipline of Programming*, Prentice-Hall, 1976.
- William D. Clinger, *Foundations of Actor Semantics*, PhD thesis, MIT, 1981.
- C. A. R. Hoare, *Communicating Sequential Processes*, Prentice Hall, 1985.
- Krzysztof R. Apt and Gordon D. Plotkin, "Countable Nondeterminism and Random Assignment", *Journal of the ACM* 33(4):724-767, 1986.
- Daniele Varacca and Glynn Winskel, "Distributing Probability over Non-determinism", *Mathematical Structures in Computer Science* 16(1):87-113, 2006.
