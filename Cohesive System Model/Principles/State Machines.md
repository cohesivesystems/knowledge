---
realm: Principles
kind: principle
created: 2026-06-30
updated: 2026-12-03
aliases:
  - State Machine
  - Transition System
  - Labelled Transition System
  - Labeled Transition System
  - Moore Machine
  - Mealy Machine
  - Finite State Transducer
---

# State Machines

State machines are a modeling principle for [[Behavior|behavior]] described by current [[State|state]], admissible [[Transition|transitions]], inputs, and outputs.

State machines are the state-space view of behavior. [[Event-State Duality|Event-state duality]] relates them to the event-space view of schedules and [[Process|processes]], and [[Element-Predicate Duality|element-predicate duality]] relates them to the predicate-space view of properties and [[Assurance and Evidence|assurance]]. Category theory presents both relationships through algebras and coalgebras, described [[#Algebras, Coalgebras, and Duality|below]].

A common input-output step form is:

$$
\operatorname{step}\colon \mathsf{Input} \times \mathsf{State}
\longrightarrow \mathsf{Output} \times \mathsf{State}
$$

This form makes explicit that an input is interpreted relative to current state, producing both an output and a next state. The output may be empty, observational, or effectful depending on the model boundary.

A deterministic machine assigns at most one next outcome to a state and input. A nondeterministic transition system admits a set of successors. [[Nondeterminism and Choice]] asks where that multiplicity comes from and how it is resolved; [[Scheduling]] selects enabled execution steps; [[Reduction, Evaluation, and Confluence|confluence]] asks whether different paths can later join or remain observationally equivalent.

State-machine thinking is not tied to functional programming, imperative programming, object orientation, actors, workflows, databases, or distributed protocols. The same transition structure may be expressed as a pure reducer, a method on a mutable object, an actor turn, a database transaction, a workflow step, an event-sourced aggregate, or a replicated log application. Those are realization choices over the same underlying behavioral shape.

## Common Forms

Labeled transition systems describe states connected by labeled transitions:

$$
s \xrightarrow{\mathrm{label}} s'
$$

The labels may represent inputs, events, actions, commands, observations, or protocol messages. A labeled transition system may be nondeterministic: a state and label can admit multiple possible successor states.

Moore machines separate transition from output:

$$
\begin{aligned}
\operatorname{transition}&\colon \mathsf{Input} \times \mathsf{State}
  \longrightarrow \mathsf{State}, \\
\operatorname{output}&\colon \mathsf{State}
  \longrightarrow \mathsf{Output}.
\end{aligned}
$$

The observable output depends on the resulting state, not directly on the input that produced it.

Mealy machines make output part of the transition step:

$$
\operatorname{step}\colon \mathsf{Input} \times \mathsf{State}
\longrightarrow \mathsf{Output} \times \mathsf{State}
$$

The output depends on both the input and the current state.

Finite state transducers are state machines with finite state sets and input/output alphabets. They translate input strings, traces, or event sequences into output strings, traces, or event sequences while moving through finite control states.

These forms are useful reference points, but Cohesive does not require every state machine to be finite, deterministic, total, or sequential. Version histories, distributed executions, workflows, CRDT replicas, and processes may need partial orders, branching histories, merge transitions, unavailable transitions, or observer-relative projections.

## Automata and State Machines

Automata theory gives a formal account of machines that consume symbols and recognize languages or produce output. A deterministic finite automaton is commonly written as:

$$
A=(Q,\Sigma,\delta,q_0,F),
\qquad
\delta\colon Q\times\Sigma\longrightarrow Q
$$

Here $Q$ is a finite state set, $\Sigma$ is an input alphabet, $q_0$ is the initial state, and $F$ is the set of accepting states. Extending $\delta$ from symbols to words gives:

$$
w\in L(A)
\quad\Longleftrightarrow\quad
\delta^{*}(q_0,w)\in F
$$

A nondeterministic automaton instead admits a set of successors:

$$
\delta\colon Q\times\Sigma\longrightarrow\mathcal{P}(Q)
$$

Finite-state transducers add output, while general state-machine models may use infinite state, typed inputs, guards, observations, effects, and partial transition functions. Automata therefore provide a precise mathematical foundation for state-machine behavior without making every domain entity, process, protocol, or runtime machine a language recognizer.

## Algebras, Coalgebras, and Duality

A state machine can be read in two directions, and [[Algebras and Coalgebras|algebras and coalgebras]] name them. A deterministic automaton $(Q, \Sigma, \delta, q_0, F)$ illustrates both.

**As an algebra.** The initial state and the transition function, $q_0 : 1 \to Q$ and $\delta : Q \times \Sigma \to Q$, form an algebra for the functor $G(X) = 1 + X \times \Sigma$. The initial algebra for $G$ is $\Sigma^{*}$, the event histories, built from the empty history by appending one event at a time. Initiality gives a unique structure-preserving map from histories to states:

$$
\mathit{reach} : \Sigma^{*} \to Q, \qquad \mathit{reach}(w) = \delta^{*}(q_0, w)
$$

This is the fold of a history into a state. [[Reconstitution]] of an [[Event Sourcing|event-sourced]] entity is this map.

**As a coalgebra.** The acceptance predicate and the same transition function, $\mathit{acc} : Q \to 2$ and $\delta : Q \to Q^{\Sigma}$, form a coalgebra for the functor $F(X) = 2 \times X^{\Sigma}$. The final coalgebra for $F$ is the set of languages $2^{\Sigma^{*}}$: a language accepts when it contains the empty history, and its transition on $a$ is its derivative $a^{-1}L = \{\, w \mid aw \in L \,\}$. Finality gives a unique structure-preserving map from states to behaviors:

$$
\mathit{observe} : Q \to 2^{\Sigma^{*}}, \qquad \mathit{observe}(q) = \{\, w \mid \delta^{*}(q, w) \in F \,\}
$$

Each state is sent to the set of future histories it accepts. Two states are behaviorally equivalent, or bisimilar, exactly when they have the same image.

Other machines are coalgebras for other functors, and their final coalgebras supply the corresponding notions of behavior:

| Machine | Coalgebra | Behavior |
| --- | --- | --- |
| Deterministic automaton | $Q \to 2 \times Q^{\Sigma}$ | languages |
| Moore machine | $Q \to O \times Q^{I}$ | functions from input histories to outputs |
| Mealy machine | $Q \to (O \times Q)^{I}$ | causal stream functions |
| Finitely branching labeled transition system | $Q \to \mathcal{P}_{\mathrm{fin}}(L \times Q)$ | processes up to bisimulation |

### The Table Between Past and Future

Composing the two maps sends a past history $u$ to the set of futures $v$ that the automaton accepts after it:

$$
\Sigma^{*} \xrightarrow{\;\mathit{reach}\;} Q \xrightarrow{\;\mathit{observe}\;} 2^{\Sigma^{*}}
$$

Written as a table with pasts as rows and futures as columns, this is the Hankel matrix of the accepted language $L$:

$$
H(u, v) = [\, uv \in L \,]
$$

The Hankel matrix is an [[Element-Predicate Duality|element-predicate]] table: past histories are the elements, and future histories serve as predicates, the tests a state passes or fails. A state machine factors the table through its states. By the Myhill-Nerode theorem, $L$ is regular exactly when $H$ has finitely many distinct rows, and the minimal automaton has one state for each distinct row. It is the factorization in which $\mathit{reach}$ is surjective, so every state is reachable, and $\mathit{observe}$ is injective, so no two states behave alike. Identifying pasts with equal rows is the separable quotient of a Chu space. Angluin's $L^{*}$ algorithm learns an automaton by filling in a finite part of this table through membership and equivalence queries.

Reachability and observability are dual. Reversing an automaton's transitions exchanges them, which is why determinizing the reversal twice yields the minimal automaton, as in Brzozowski's algorithm. The same duality between reachability and observability appears for linear systems in [[Control Theory|control theory]].

### Relation to Event-State Duality

The algebraic view reads a state through the events that produced it. This is the schedule side of [[Event-State Duality|event-state duality]], in which a state is the set of events that have occurred. The coalgebraic view reads a state through the predicates it satisfies, the tests it passes. A state machine therefore sits between event space and predicate space, the other two corners of the [[Element-Predicate Duality#The State-Event-Predicate Triangle|state-event-predicate triangle]], and the table relating them factors through its states.

Neither view replaces the other. Different histories may reach the same state, so $\mathit{reach}$ forgets how a state was reached. Different states may behave alike, so $\mathit{observe}$ forgets internal distinctions that no test can detect. A minimal machine keeps exactly the distinctions that some future can observe.

## Properties and Temporal Logic

The predicate-space view asks which properties a machine's behavior satisfies. A property is a predicate on runs, the infinite sequences of states $s_0 \to s_1 \to \cdots$ that the machine admits, and a machine satisfies a property when every run does. [[Temporal Logic#Linear Temporal Logic|Linear temporal logic]] builds such properties from state predicates with the eventually ($\mathbf{F}$) and always ($\mathbf{G}$) operators: $\mathbf{G}\,I$ states an [[Invariant|invariant]], $\mathbf{F}\,P$ states that $P$ is eventually reached, and $\mathbf{G}(P \rightarrow \mathbf{F}\,Q)$ states that every request is eventually answered. [[Safety and Liveness|Safety and liveness]] classify such properties, and [[Fairness|fairness]] states which runs are excluded for postponing an enabled transition forever.

Which properties can tell two machines apart depends on the logic. A linear-time logic cannot distinguish machines with the same runs, while branching-time and modal logics can. For finitely branching transition systems, the Hennessy-Milner theorem makes the coalgebraic connection exact: two states satisfy the same modal formulas exactly when they are bisimilar. Modal formulas are the predicates of the coalgebraic view, and bisimulation identifies the states that no such predicate separates. See [[Temporal Logic#Linear and Branching Views|linear and branching views]].

## Composition and Correspondence

State machines compose when the output of one machine is bound to an input of another. For machines $M_i=(S_i,I_i,O_i,\delta_i)$ and $M_j=(S_j,I_j,O_j,\delta_j)$, an output-to-input binding can be written as a partial map:

$$
b_{ij}\colon O_i\rightharpoonup I_j
$$

One composed step then has the form:

$$
\delta_i(x_i,s_i)=(o_i,s_i'),
\qquad
x_j=b_{ij}(o_i),
\qquad
\delta_j(x_j,s_j)=(o_j,s_j')
$$

The binding establishes correspondence, not identity. The emitting machine's output, the carried [[Interaction|interaction]], the receiving machine's input, and the receiving transition remain distinct roles and occurrences. The composition may be [[Synchrony and Asynchrony|synchronous or asynchronous]]. A synchronous interaction can coordinate the steps or make one participant wait, but it creates one transition or commit boundary only when the model declares a shared boundary. In asynchronous composition, emission, transport or admission, receipt, and the receiving transition progress as separate occurrences under explicit delivery, ordering, and recovery rules.

A process machine can coordinate one or more entity machines. Its state records process position, pending work, replies, timeouts, and recovery progress; each entity machine retains authority over its own state and transitions. The process machine may retain observer-relative snapshots or projections of entity state, but those copies do not transfer semantic authority from the entity machine. It issues commands or requests and consumes resulting events or observations through the entities' declared transition boundaries.

Participant machines can likewise correspond across organizational boundaries. In logistics, a shipper machine and a carrier machine may interact as follows:

$$
\begin{aligned}
\mathsf{Shipper}\colon\quad
&\mathsf{Planned}
\xrightarrow{\operatorname{emit}(\mathsf{Tender})}
\mathsf{Tendered}
\xrightarrow{\operatorname{receive}(\mathsf{Accepted})}
\mathsf{Assigned}, \\
\mathsf{Carrier}\colon\quad
&\mathsf{Available}
\xrightarrow{\operatorname{receive}(\mathsf{Tender})\,/\,\operatorname{emit}(\mathsf{Accepted})}
\mathsf{Assigned}.
\end{aligned}
$$

The two `Assigned` states are observer-relative states in different authority boundaries. Their correspondence is established by an [[Interaction Protocols|interaction protocol]], correlation, and evidence about the tender and acceptance; equal labels do not make them one state or one atomic transition.

## Finite-State Coherence and Enabled Transitions

For a sequential finite-state machine, let $a_q$ indicate whether state $q$ is active. A coherent configuration has exactly one active state:

$$
a_q\in\{0,1\},
\qquad
\sum_{q\in Q}a_q=1
$$

Let a transition $t$ have source $\operatorname{src}(t)$, input label $\operatorname{in}(t)$, guard $g_t$, output $\operatorname{out}(t)$, and target $\operatorname{dst}(t)$. It is enabled for input $x$ and observation context $c$ exactly when its source is active, its input matches, and its guard holds:

$$
\operatorname{enabled}(t,x,c)
\quad\Longleftrightarrow\quad
a_{\operatorname{src}(t)}=1
\;\land\;
\operatorname{in}(t)=x
\;\land\;
g_t(c)
$$

States are active or inactive; transitions are enabled or disabled. An enabled transition becomes the firing transition only after deterministic selection or explicit [[Nondeterminism and Choice|choice]] and [[Arbitration|arbitration]]. A coherent committed step deactivates the source, activates the selected target, and emits only the output attached to that selected transition.

For example:

$$
\mathsf{Draft}\xrightarrow{\mathsf{submit}}\mathsf{Submitted},
\qquad
\mathsf{Submitted}\xrightarrow{\mathsf{approve}}\mathsf{Approved},
\qquad
\mathsf{Submitted}\xrightarrow{\mathsf{reject}}\mathsf{Rejected}
$$

When $\mathsf{Submitted}$ is active, the `submit` transition is disabled because its source is inactive. The `approve` and `reject` transitions are structurally eligible; the current input and guards determine which are enabled. If `approve` is selected and committed, the next configuration satisfies:

$$
a'_{\mathsf{Approved}}=1,
\qquad
a'_q=0\quad\text{for every }q\neq\mathsf{Approved}
$$

Concurrent or hierarchical machines replace the single global one-hot condition with one coherent active configuration per exclusive region. Their product state records the active tuple, while synchronization constraints determine which regional transitions may fire together.

## Event Concurrency and Sequential State

State-machine notation usually presents one transition after another, but sequentiality is a property of the selected history shape rather than an unconditional part of the definition. Concurrent or distributed events may lack an established [[Happened-Before|happened-before]] order:

$$
e_1 \parallel e_2
\quad\Longleftrightarrow\quad
\neg(e_1\prec e_2)\;\land\;\neg(e_2\prec e_1)
$$

For an entity whose authoritative state history must remain linear, those concurrent inputs cannot both advance the same current version independently. [[Concurrency Control|Concurrency control]] must select or validate an admissible order $\pi$ before the inputs are committed as a sequential state history:

$$
s_{k+1}=\delta\!\left(e_{\pi(k)},s_k\right)
$$

$$
s_0
\xrightarrow{e_{\pi(1)}}s_1
\xrightarrow{e_{\pi(2)}}s_2
\xrightarrow{e_{\pi(3)}}\cdots
$$

This is one operational consequence of [[Event-State Duality|event-state duality]]. Events emphasize occurrence, causality, and potentially concurrent schedules; state samples emphasize the condition established at selected cuts. Folding events into one linear state history requires an ordering and admission rule. The resulting state sequence does not prove that the input events occurred sequentially before they reached the authority boundary, nor does it preserve every distinction in their original partial order.

Common serialization mechanisms establish different guarantees.

**Actor serialization.** The [[Actor Model|actor model]] makes serialized interpretation the default at one actor boundary. Concurrent sends remain unordered until mailbox delivery, arbitration, and scheduling select a reception order. Once selected, one mailbox turn typically interprets and commits one step of the actor's internal sequential state machine. This proves per-actor serialization only when the actor owns the relevant entity transition boundary.

**Expected-version or ETag checks.** Optimistic concurrency admits a transition computed from version $v$ only if $v$ is still current:

$$
\operatorname{commit}(s_v\to s_{v+1})
\quad\Longleftrightarrow\quad
\operatorname{currentVersion}=v
$$

A stale attempt is rejected and may be recomputed from a newer observation. The version check prevents two successors from committing from the same current version, but it does not itself make retries idempotent. When a client cannot know whether an earlier attempt committed, or when retry can repeat an external effect, a stable command or event identity and an explicit [[Idempotency|idempotency]] rule are also required.

**Distributed locks and leases.** A distributed lock or lease can serialize access when exclusive ownership remains valid through commit. In a distributed system, a fencing token or equivalent monotone ownership epoch is needed so the commit boundary can reject a delayed former holder after its lease expires. A lock changes access and progress behavior; it does not by itself establish semantic [[Authority|authority]] or make emitted effects atomic with the protected state.

Actor serialization, optimistic version checks, and locks can all realize a sequential entity machine, but they make different assumptions about ownership, failure, retry, scheduling, and [[Progress Conditions|progress]]. The model should state which boundary becomes sequential and which event relationships remain concurrent outside it.

## Cohesive Interpretation

In Cohesive terms, state machines relate:

- [[State|state]] as the condition being advanced.
- [[Transition|transitions]] as admissible movement between states.
- [[Command|commands]], [[Event|events]], observations, signals, or messages as inputs.
- Endogenous events, observations, acknowledgments, emitted [[Effect|effects]], or nil as outputs.
- [[Behavior|behavior]] as the resulting run, trace, or state history.

An [[Entity|entity]] can be modeled as a state machine when commands are interpreted against current entity state and committed as controlled transitions. A [[Process|process]] can be modeled as a state machine when its state records phase, pending work, timeouts, decisions, and emitted effects. A projection can be modeled as a state machine when source events are folded into derived observation state.

Cohesive provides multiple implementation paths by composing operational concerns:

- [[Reconstitution|Reconstitution]] recovers the state or observation needed to interpret the next input.
- [[Persistence|Persistence]] chooses which state, history, checkpoints, events, or effect records become durable truth.
- Execution serialization, [[Ordering|ordering]], and [[Concurrency Control|concurrency control]] determine which attempted transitions may be interpreted and committed together or one at a time.
- [[Effect Models|Effect models]] and [[Commit Boundaries|commit boundaries]] define which outputs are accepted, persisted, published, retried, acknowledged, or compensated.

This composition keeps the state-machine model separate from the mechanism that realizes it. A single behavioral model can be realized through current-state storage, event sourcing, actor identity serialization, workflow histories, replicated logs, CRDT merge rules, or database transactions when the chosen mechanisms preserve the required transition semantics.

## Sheaf View

[[Systems Sheaf Semantics|Systems sheaf semantics]] provides a way to examine state-machine behavior across observers, boundaries, cuts, and projections. A run, trace, state history, enabled-transition set, or output history can be treated as a section over a context.

Restriction maps can hide labels, select a time interval, project to one [[Observer|observer]], reduce state shape, or expose only a read model. Compatibility asks whether partial views of the machine agree where they overlap. Gluing and descent ask whether compatible local runs determine a coherent larger behavior.

This is especially useful when the state machine is distributed, observer-relative, partially observed, or non-sequential. The question is not only "what is the next state?" but also "which local state-machine views are compatible, and what global behavior do they determine, if any?"

## External References

- A. Nerode, [Linear Automaton Transformations](https://doi.org/10.1090/S0002-9939-1958-0135681-9), *Proceedings of the American Mathematical Society* 9(4):541-544, 1958.
- Michael A. Arbib and Ernest G. Manes, [Adjoint Machines, State-Behavior Machines, and Duality](https://doi.org/10.1016/0022-4049(75)90028-6), *Journal of Pure and Applied Algebra* 6(3):313-344, 1975.
- Dana Angluin, [Learning Regular Sets from Queries and Counterexamples](https://doi.org/10.1016/0890-5401(87)90052-6), *Information and Computation* 75(2):87-106, 1987.
- Matthew Hennessy and Robin Milner, [Algebraic Laws for Nondeterminism and Concurrency](https://doi.org/10.1145/2455.2460), *Journal of the ACM* 32(1):137-161, 1985.
- J. J. M. M. Rutten, [Universal Coalgebra: A Theory of Systems](https://doi.org/10.1016/S0304-3975(00)00056-6), *Theoretical Computer Science* 249(1):3-80, 2000.
- Filippo Bonchi, Marcello M. Bonsangue, Jan J. M. M. Rutten, and Alexandra Silva, [Brzozowski's Algorithm (Co)Algebraically](https://doi.org/10.1007/978-3-642-29485-3_2), *Logic and Program Semantics*, LNCS 7230, 12-23, 2012.
