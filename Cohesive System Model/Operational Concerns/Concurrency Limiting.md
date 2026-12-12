---
realm: Operational Concerns
kind: operational-concern
created: 2026-12-11
updated: 2026-12-11
status: draft
aliases:
  - Concurrency Limit
  - Concurrency Limits
  - In-Flight Limit
  - Bulkhead
  - Bulkheads
---

# Concurrency Limiting

Concurrency limiting bounds how many admitted units of work may be in progress at the same time at a declared [[Boundaries|boundary]]. A unit of work holds a permit from the time it is admitted until a declared release point, and new work waits or is refused while every permit is held.

It is one of the [[Overload Control|overload-control]] mechanisms. Where [[Rate Limiting|rate limiting]] bounds arrivals per unit of time, concurrency limiting bounds the work in progress.

## Concurrency and Rate

[[Queueing Theory|Little's law]] relates the two. With mean work in progress $L$, throughput $\lambda$, and mean time in system $W$, $L = \lambda W$. A concurrency limit $C$ therefore bounds throughput by $C / W$.

That bound moves with latency. When a dependency slows down, $W$ rises and the same limit admits less work per second, so the limit tightens itself as the boundary degrades. A fixed rate limit does not: it keeps admitting the same arrivals per second while latency grows, and the excess accumulates as queued or in-flight work. This is why concurrency limits are often the better primary protection for a boundary whose latency varies, while rate limits express time-based budgets and fairness across subjects.

The two can also fail differently. A concurrency limit does not bound a burst of very short requests that complete before the limit is reached. A rate limit does not bound the work in progress when each request becomes slow.

## What Is Counted

A concurrency limit should declare:

- **The unit.** Requests, connections, sessions, threads, database connections, bytes in flight, or a cost-weighted measure. The unit should match the resource that is actually constrained.
- **The scope.** Per instance, per dependency, per tenant, per work class, or global.
- **The release point.** Response sent, handler returned, downstream acknowledgment received, effect committed, or lease expired. The release point defines what "in progress" means. Releasing at the response while background work continues undercounts the load.
- **The response when no permit is free.** Wait in a queue, reject immediately, shed lower-priority work, or defer.

A queue in front of a concurrency limit converts the limit into queueing delay. That queue needs its own bound, a timeout or deadline, and a policy for work whose caller has already given up. Otherwise the limit protects the resource while the waiting work grows without bound.

## Bulkheads

A bulkhead partitions concurrency so that exhaustion in one compartment cannot consume the capacity of another. Separate permit pools per dependency, tenant, or work class mean that a slow dependency can exhaust only its own pool, not the threads or connections the rest of the system needs. Nygard named the pattern after the watertight compartments of a ship's hull.

The cost is stranded capacity. A compartment's unused permits cannot serve another compartment's demand, so partitioning trades peak utilization for isolation. Shared pools with per-compartment maximums or reserved minimums are intermediate choices.

## Relation to Parallelism

[[Parallelism]] describes how many execution resources work at once. Its degree is set by workers, threads, partitions, or fanout. A concurrency limit bounds admitted work, whether or not that work currently occupies an execution resource.

The two coincide when each in-flight unit occupies exactly one worker, as in a thread-per-request server. They diverge with asynchronous I/O, where one thread can hold many units in flight while they wait on dependencies. A limit on threads then no longer bounds the load placed on those dependencies, and the concurrency limit must be stated separately.

## Adaptive Form

The permit count can be the manipulated variable of a [[Control Models|control model]]. Common controlled variables are latency, queueing delay, and the rate of rejections or timeouts. [[Additive Increase Multiplicative Decrease|AIMD]] raises the limit slowly while latency stays near its baseline and cuts it proportionally when latency rises. Gradient-style controllers compare short-term latency with a longer-term baseline.

Netflix's concurrency-limits library applies such controllers to RPC servers and clients. Breakwater applies the same idea from the server side: it issues credits, which are grants of concurrency, to clients according to measured queueing delay.

Adaptive limits inherit the hazards of [[Control Theory|feedback control]]. Latency can rise because of a downstream dependency rather than local saturation, so the controller may shrink a limit that is not the bottleneck. Many independent clients adjusting their own limits against a shared server form a distributed control loop whose aggregate behavior must be considered.

## Not Concurrency Control

[[Concurrency Control]] decides which interleavings of concurrent transactions or histories are valid. It provides isolation and is judged by serializability or a weaker isolation level. Concurrency limiting provides no isolation. It decides how many units may run at once.

A concurrency limit can reduce lock waits, aborts, and contention, so it can improve the throughput of a concurrency-control mechanism. It does not make concurrent work correct.

## Modeling Checks

- Which resource is constrained, and does the counted unit match it?
- Where is a permit acquired and released, and does the release point cover all work the unit causes?
- What happens when no permit is free, and how long may work wait?
- Is the limit per instance or shared, and how does the aggregate scale with the number of instances?
- Which compartments isolate which failures, and how much capacity can be stranded?
- If the limit is adaptive, which signal drives it, and can that signal be caused by something other than local saturation?

## Formal relations

- `refines`: [[Overload Control]] — Gives the overload mechanism that bounds work in progress, the quantity whose throughput bound tightens automatically as latency rises.
- `distinguished_from`: [[Concurrency Control]] — Concurrency limiting bounds how many units run at once; concurrency control decides which concurrent histories are valid. A limit can reduce contention but provides no isolation.

## External References

- John D. C. Little, [A Proof for the Queuing Formula: $L=\lambda W$](https://doi.org/10.1287/opre.9.3.383), *Operations Research* 9(3):383-387, 1961.
- Michael T. Nygard, [Release It! Design and Deploy Production-Ready Software](https://pragprog.com/titles/mnee2/release-it-second-edition/), 2nd edition, Pragmatic Bookshelf, 2018. The "Stability Patterns" chapter covers bulkheads.
- Eran Landau, William Thurston, and Tim Bozarth, [Performance Under Load](https://netflixtechblog.medium.com/performance-under-load-3e6fa9a60581), Netflix Technology Blog, 2018.
- Netflix, [concurrency-limits](https://github.com/Netflix/concurrency-limits).
- Inho Cho, Ahmed Saeed, Joshua Fried, Seo Jin Park, Mohammad Alizadeh, and Adam Belay, [Overload Control for µs-scale RPCs with Breakwater](https://www.usenix.org/conference/osdi20/presentation/cho), *OSDI '20*, pages 299-314, 2020.
