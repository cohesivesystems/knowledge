---
realm: Principles
kind: principle
created: 2026-12-03
updated: 2026-12-03
status: draft
aliases:
  - Chu Space
  - Chu Spaces
  - Points and Predicates
---

# Element-Predicate Duality

Element-predicate duality is the relationship between the elements of a thing and the predicates that can be asserted of them. Programmers use it whenever a `Predicate<T>`, a function `T -> Bool`, selects items from a collection: the predicate picks out elements, and with enough predicates it singles out one item. The relationship reads in both directions. A predicate is a function on elements, and an element is equally a function on predicates, the one that evaluates each predicate at that element:

$$
\begin{aligned}
p &: \mathsf{Element} \to \mathsf{Bool} \\
x &: \mathsf{Predicate} \to \mathsf{Bool}, \qquad x(p) = p(x)
\end{aligned}
$$

It is an instance of [[Duality and Symmetry|duality and symmetry]], and [[Event-State Duality|event-state duality]] is its most important instance in the model.

## Duality as Reversal

The essence of duality is reversal. Negating real numbers reverses their order while exchanging $\max$ with $\min$ and floor with ceiling. Complementing a Boolean algebra reverses its order while exchanging true with false and conjunction with disjunction, which is De Morgan duality. Taking the opposite of a category reverses its arrows while exchanging limits with colimits. The third generalizes the first two, since an order is a category with an arrow from $a$ to $b$ whenever $a \le b$.

Element-predicate duality arises from categorical duality by choosing two objects: $g$ to serve as a singleton and $k$ to serve as truth values. For any object $a$:

- the elements of $a$ are the arrows $g \to a$;
- the predicates on $a$ are the arrows $a \to k$;
- applying a predicate to an element is composition, $g \to a \to k$, which yields an arrow $g \to k$.

The arrows $g \to k$ form the set of truth values $K$. Reversing the category exchanges the roles of $g$ and $k$, so elements become predicates and predicates become elements, while $K$ stays the same and every application yields the same truth value as before. For sets the natural choice is $g = \{0\}$ and $k = \{0, 1\}$, which gives elements and subsets. For locally compact abelian groups the natural choice is the integers and the unit circle, which gives Pontryagin duality.

## Chu Spaces

Keeping only the elements, the predicates, and the results of application gives a table. A Chu space over $K$ is a triple $(A, r, X)$, where $A$ is a set of elements, $X$ is a set of predicates, and $r : A \times X \to K$ gives the value of each predicate at each element. Its dual is $(X, \check{r}, A)$: the same table transposed.

$$
r(a, x) = x(a) \qquad \check{r}(x, a) = r(a, x)
$$

Rows describe elements by the predicates they satisfy, and columns describe predicates by the elements that satisfy them. Two conditions remove redundancy:

- **Extensional:** no two columns are equal, so a predicate is determined by which elements satisfy it. Each predicate can then be identified with a function $A \to K$, and the Chu space is a pair $(A, X)$ with $X \subseteq K^{A}$.
- **Separable:** no two rows are equal, so elements that satisfy the same predicates are the same element. This is Leibniz's identity of indiscernibles.

A biextensional Chu space is both. Biextensional Chu spaces are to Chu spaces as partial orders are to preorders: equivalent elements are identified.

Not every function $A \to K$ need be admitted as a predicate. Which predicates are admitted is where the structure lives. A Chu space is a generalized topological space whose open sets, the admitted predicates, need not be closed under union or intersection, and whose truth values need not be two.

### Morphisms

A map from $(A, r, X)$ to $(B, s, Y)$ is a pair of functions in opposite directions, $f : A \to B$ on elements and $g : Y \to X$ on predicates, such that

$$
s(f(a), y) = r(a, g(y))
$$

Elements move forward and predicates move backward. Asking whether $y$ holds after moving $a$ by $f$ is the same as asking whether $g(y)$ held of $a$ before. When predicates are functions, $g(y) = y \circ f$. This is continuity in topology, where the inverse image of an open set is open. In programming it is the duality between state transformers and predicate transformers: a program moves states forward and pulls postconditions back to preconditions, as in Dijkstra's weakest preconditions.

### Beyond Truth and Falsity

$K$ need not be Boolean. A richer $K$ records more about how an element stands with respect to a predicate. When $K$ carries the structure of a [[Lawvere Distance#Quantales|quantale]], the table induces distances on both elements and predicates, and Plotkin's theorem shows that this induced structure is all the enriched structure there is. [[Event-State Duality#Measures Induced by the Table|Event-state duality]] uses this to derive time and information from a single table.

## Instances in the Model

- **Event-state duality.** A schedule is a Chu space with events as elements and states as predicates. An automaton is its transpose, with states as elements and events as predicates.
- **Automata.** The Hankel matrix of a language relates past histories to future histories by whether their concatenation is accepted. A [[State Machines#Algebras, Coalgebras, and Duality|state machine]] factors this table through its states, with reachability as an algebra map from histories and observability as a coalgebra map to behaviors.
- **Observables.** An [[Observable|observable]] is a predicate on state valued in a richer $K$. The state is known by how it answers its observables.
- **Invariants.** An [[Invariant|invariant]] is a predicate that every admitted state must satisfy.
- **The Yoneda lemma.** The [[Yoneda Lemma|Yoneda lemma]] characterizes an object by its relationships to all others. Element-predicate duality is its elementary form, and [[Lawvere Distance#Points as Distance Profiles|Lawvere distance]] gives its metric form.

## The State-Event-Predicate Triangle

Three spaces in the model relate pairwise by element-predicate duality.

- **State space**, studied through [[State Machines|state machines]]: the possible states of a system and the transitions among them.
- **Event space**, studied through [[Process|processes]] and [[Process Calculi|process calculi]]: the occurrences of a system and the order and choice among them.
- **Predicate space**, studied through [[Assurance and Evidence|assurance]]: the properties claimed of a system and the evidence for them.

Each side of the triangle is a table relating the elements of one space to those of another:

| Side | Table entry | Reading | Theory |
| --- | --- | --- | --- |
| States and events | has event $e$ occurred in state $x$? | [[Event-State Duality\|event-state duality]] | automata and schedules |
| States and predicates | does state $x$ satisfy predicate $P$? | invariants, assertions, observables | state predicates, Hoare logic |
| Events and predicates | what must hold before $e$ for $P$ to hold after? | preconditions, trace properties | predicate transformers, [[Temporal Logic\|temporal logic]], [[Safety and Liveness\|safety and liveness]] |

The sides fit together. Events act on states forward as transitions and on predicates backward as predicate transformers. An invariant $I$ is preserved by event $e$ exactly when $I$ implies the weakest precondition of $e$ with respect to $I$. A property of whole histories, such as a safety or liveness property, is a predicate on the event side, and its truth at a state depends on which events have occurred there.

Assurance also needs more than Boolean truth values. [[Assurance and Evidence|Assurance]] distinguishes established, conditional, refuted, and unknown claims, and warns that failure to derive a claim is not derivation of its failure. That is the distinction between not yet and never that richer $K$ draw in event-state duality, and the absence of excluded middle that [[Lawvere Distance#Implication and Heyting Algebras|Heyting algebras]] formalize. Predicate space is therefore naturally valued in an enriched $K$, as event space and state space are.

## Modeling Checks

- What are the elements, what are the predicates, and what are the truth values?
- Which predicates are admitted, and what structure does that choice express?
- Are elements with the same answers to every predicate treated as identical?
- Do maps move elements forward and pull predicates back consistently?
- Is a Boolean answer enough, or must unknown, partial, or graded answers be kept distinct?

## Formal relations

- `refines`: [[Duality and Symmetry]] — Gives the general duality between elements and predicates, of which event-state duality and the state-event-predicate triangle are instances.

## External References

- Vaughan R. Pratt, [Event-State Duality: The Enriched Case](https://doi.org/10.1007/3-540-45694-5_3), CONCUR 2002, LNCS, 41-56, Section 2. [PDF](https://boole.stanford.edu/pub/concur02.pdf)
- Vaughan R. Pratt, [Chu Spaces as a Semantic Bridge between Linear Logic and Mathematics](https://doi.org/10.1016/S0304-3975(01)00169-4), *Theoretical Computer Science* 294(3):439-471, 2003.
- Michael Barr, [*-Autonomous Categories](https://doi.org/10.1007/BFb0064579), Lecture Notes in Mathematics 752, Springer, 1979.
- Edsger W. Dijkstra, [Guarded Commands, Nondeterminacy and Formal Derivation of Programs](https://doi.org/10.1145/360933.360975), *Communications of the ACM* 18(8):453-457, 1975.
- Michael B. Smyth, [Power Domains and Predicate Transformers: A Topological View](https://doi.org/10.1007/BFb0036946), ICALP 1983, LNCS 154, 662-675.
