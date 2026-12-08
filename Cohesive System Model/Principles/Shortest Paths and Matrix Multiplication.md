---
realm: Principles
kind: principle
created: 2026-12-03
updated: 2026-12-03
status: draft
aliases:
  - Algebraic Path Problem
  - Floyd-Warshall Algorithm
  - Min-Plus Matrix Multiplication
  - Tropical Semiring
  - Gauss-Kleene-Floyd-Warshall Connection
---

# Shortest Paths and Matrix Multiplication

All-pairs shortest paths can be computed by matrix multiplication in which addition is replaced by $\min$ and multiplication by $+$. Replacing those two operations with others yields transitive closure, regular expressions for automata, and matrix inversion from the same algorithm. The value set that parametrizes the algorithm plays the same role as the base of enrichment for a [[Lawvere Distance|Lawvere distance]]. Computer science and category theory arrived at this structure independently and at about the same time.

## Shortest Paths as Matrix Products

Represent a weighted directed graph on $n$ vertices as a matrix $W$, where $W(i, j)$ is the weight of the edge from $i$ to $j$, $\infty$ when there is no edge, and $0$ on the diagonal. The best path from $i$ to $j$ with at most two edges chooses the best intermediate vertex:

$$
W^{2}(i, j) = \min_{k} \big( W(i, k) + W(k, j) \big)
$$

This is the ordinary matrix product

$$
(AB)(i, j) = \sum_{k} A(i, k) \cdot B(k, j)
$$

with $\sum$ read as $\min$ and $\cdot$ read as $+$. The structure $([0, \infty], \min, +)$ is called the min-plus or tropical semiring.

Because the diagonal is $0$, the power $W^{m}$ gives the best path with at most $m$ edges. With nonnegative weights, no shortest path needs more than $n - 1$ edges, so $W^{n-1}$ holds all-pairs shortest distances. Repeated squaring computes it with about $\log_2 n$ matrix products. In general the result is the closure

$$
W^{*} = I \oplus W \oplus W^{2} \oplus W^{3} \oplus \cdots
$$

where $\oplus$ is entrywise $\min$ and the identity $I$ has $0$ on the diagonal and $\infty$ elsewhere.

### Floyd-Warshall

The Floyd-Warshall algorithm reaches the same closure in $n^{3}$ steps by inducting on which vertices may serve as intermediates rather than on path length. After round $k$, $d(i, j)$ is the best path whose intermediate vertices are among the first $k$:

$$
d(i, j) \leftarrow \min\big( d(i, j),\; d(i, k) + d(k, j) \big) \qquad \text{for } k = 1, \dots, n
$$

### Single-Source Iteration

Bellman-Ford computes distances from one source by multiplying a vector by the matrix until it stops changing:

$$
d \leftarrow d \oplus (d \otimes W)
$$

Distance-vector routing protocols run this iteration in a distributed way. Each router repeatedly combines its neighbors' advertised distances with the cost of the link to each neighbor.

## The Semiring Generalization

Any semiring supports matrix multiplication. Eliminating a vertex also requires a star operation for the loop values encountered. In a complete semiring, the star sums all finite repetitions, and distributivity over those sums gives the elimination rule below.

$$
d(i, j) \leftarrow d(i, j) \oplus \big( d(i, k) \otimes d(k, k)^{*} \otimes d(k, j) \big)
$$

The star $d(k, k)^{*}$ accounts for paths that go around $k$ any number of times. When staying put is already the best value, as with nonnegative costs, the star is the unit and drops out.

| Semiring | $\oplus$ | $\otimes$ | Closure computes | Algorithm |
| --- | --- | --- | --- | --- |
| Booleans | $\lor$ | $\land$ | reachability, transitive closure | Roy 1959, Warshall 1962 |
| Min-plus | $\min$ | $+$ | all-pairs shortest paths | Floyd 1962 |
| Languages | $\cup$ | concatenation | a regular expression for the paths of an automaton | Kleene 1956 |
| Real numbers | $+$ | $\times$ | $(I - A)^{-1} = I + A + A^{2} + \cdots$ when the spectral radius of $A$ is below one | Gauss |

Robert and Ferland described semiring-based path algorithms in 1968. When the path sum exists and composition distributes over it, the matrix closure is a [[Fixed Points|fixed point]] of $X \mapsto I \oplus W \otimes X$. Recursive path queries in [[Relational and Logic Programming|relational and logic programming]] use this same equation.

## Relation to Lawvere Distance

A weighted graph is a matrix of values in $V$, and matrix multiplication over $V$ composes such matrices: one step through the first matrix followed by one step through the second. A [[Lawvere Distance|Lawvere metric space]] uses the reverse of ordinary numerical order as its enrichment order. Its distance matrix $d$ satisfies reflexivity and transitivity in that order.

$$
I \le d \qquad d \otimes d \le d
$$

The first law is $d(x, x) = 0$. The second, read entrywise, is the triangle inequality: composing two steps never beats the direct distance. Together they say that $d$ equals its own closure, $d = d^{*}$.

For nonnegative edge weights, shortest-path distances form the greatest directed distance function in ordinary pointwise numerical order with $d(i,j)$ bounded above by each edge weight from $i$ to $j$. The triangle inequality bounds any such distance by the cost of every path between its endpoints. In the reversed enrichment order, this makes the shortest-path distance the least such distance. More generally, a [[Lawvere Distance#Quantales|quantale]] supplies the joins and distributivity needed to form the enriched path closure.

## Parallel Development

The two lines of work abstracted different things.

- **Algorithms.** Kleene (1956), Roy (1959), Warshall (1962), and Floyd (1962) each solved a path problem. Floyd observed that Warshall's transitive-closure procedure computes shortest paths when Booleans become distances, disjunction becomes $\min$, and conjunction becomes addition. Robert and Ferland (1968) then parametrized the algorithm by a semiring.
- **Categories.** Eilenberg and Kelly (1966) defined categories whose hom-sets are replaced by objects of a closed monoidal category $V$. Lawvere (1973) showed that metric spaces are such categories for $V = [0, \infty]$, with the triangle inequality as composition.

Computer science abstracted the algorithm by parametrizing it over a semiring. Category theory abstracted the object by parametrizing hom-sets over a base of enrichment. The semiring plays for the algorithm the role that $V$ plays for enrichment. Pratt drew the connection in 1989 and later noted that the two had developed independently. He used it in [[Event-State Duality|event-state duality]] to treat time and information as distances computed this way.

## Systems Uses

- **Dependency and reachability.** The transitive closure of a dependency graph answers which components are affected by a change. The closure of message and program-order edges gives [[Happened-Before|happened-before]].
- **Latency and cost budgets.** Min-plus closure gives the best end-to-end latency or cost between every pair of services.
- **Routing.** Distance-vector protocols are distributed Bellman-Ford iterations.
- **Capacity and reliability.** Other semirings give widest paths and most reliable paths, as listed under [[Lawvere Distance#Examples|Lawvere distance examples]].
- **Recursive queries.** Datalog-style recursion over a semiring computes the same closures.

## Modeling Checks

- Which semiring matches the question: reachability, cost, capacity, reliability, or the set of paths itself?
- Does $\otimes$ distribute over $\oplus$, so that the elimination order does not matter?
- Can a loop improve a value, as with negative costs, and if so does the star exist?
- Is the closure computed centrally, by elimination, or by distributed iteration?

## Formal relations

- `corresponds_to`: [[Lawvere Distance]] — Min-plus closure of a nonnegatively weighted graph gives the directed distances of its generated Lawvere metric space.

## External References

- S. C. Kleene, Representation of Events in Nerve Nets and Finite Automata, in *Automata Studies*, Princeton University Press, 1956, 3-42.
- B. Roy, Transitivité et connexité, *Comptes Rendus de l'Académie des Sciences* 249, 1959, 216-218.
- Stephen Warshall, [A Theorem on Boolean Matrices](https://doi.org/10.1145/321105.321107), *Journal of the ACM* 9(1):11-12, 1962.
- Robert W. Floyd, [Algorithm 97: Shortest Path](https://doi.org/10.1145/367766.368168), *Communications of the ACM* 5(6):345, 1962.
- Samuel Eilenberg and G. Max Kelly, [Closed Categories](https://doi.org/10.1007/978-3-642-99902-4_22), *Proceedings of the Conference on Categorical Algebra*, Springer, 1966, 421-562.
- P. Robert and J. Ferland, Généralisation de l'algorithme de Warshall, *Revue Française d'Informatique et de Recherche Opérationnelle* 2, 1968, 13-25.
- F. William Lawvere, [Metric Spaces, Generalized Logic, and Closed Categories](http://www.tac.mta.ca/tac/reprints/articles/1/tr1.pdf), *Rendiconti del Seminario Matematico e Fisico di Milano* 43, 1973.
- Vaughan R. Pratt, Enriched Categories and the Floyd-Warshall Connection, *Proceedings of the First International Conference on Algebraic Methodology and Software Technology*, Iowa City, 1989, 177-180.
- Vaughan R. Pratt, [Event-State Duality: The Enriched Case](https://boole.stanford.edu/pub/concur02.pdf), CONCUR 2002, Section 4.
