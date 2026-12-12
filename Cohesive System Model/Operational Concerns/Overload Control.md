---
realm: Operational Concerns
kind: operational-concern
created: 2026-12-11
updated: 2026-12-11
status: draft
aliases:
  - Load Control
  - Overload Protection
---

# Overload Control

Overload control is the family of mechanisms that keep a system doing useful work when the load offered to a [[Boundaries|boundary]] exceeds, or threatens to exceed, the capacity that boundary can sustain. Its members limit how much work arrives, how much is in progress, how often work is repeated, and which work is accepted at all.

The goal is useful completed work within its deadlines, not maximum accepted work or maximum utilization. An overloaded boundary that accepts everything usually completes less: queues grow, latency exceeds client timeouts, timed-out work is retried, and the system spends its capacity on attempts whose results nobody will use. [[Scalability]] describes this non-monotonic region, and [[Metastability|metastability]] describes the case where the degraded regime persists after the initiating load has passed.

## What Overload Is

A boundary is overloaded when offered load persistently exceeds its sustainable effective capacity. Both quantities are boundary-relative:

- **Offered load** counts every attempt that reaches the boundary, including retries, duplicated fanout, health checks, and work whose caller has already given up.
- **Effective capacity** is the rate of useful completions the boundary can sustain under its current contention, coordination, cache, and dependency conditions. It falls as overload adds queueing, lock contention, context switching, and abandoned work.

For arrival rate $\lambda$ and mean time in system $W$, [[Queueing Theory|Little's law]] gives the mean work in progress $L = \lambda W$. A limit on $L$, on $\lambda$, or on which arrivals count as admitted therefore constrains the others. The mechanisms below differ in which of these quantities they limit directly.

## Mechanisms by What They Limit

| Mechanism | What it limits | Typical response when the limit is reached |
| --- | --- | --- |
| [[Rate Limiting\|Rate limiting]], including throttling | Work per unit of time for a declared subject | Delay, pace, queue, or reject |
| [[Concurrency Limiting\|Concurrency limiting]], including bulkheads | Work in progress at the same time | Wait in a bounded queue, or reject |
| [[Admission Control and Load Shedding\|Admission control and load shedding]] | Which offered or admitted work is accepted or kept | Refuse, defer, degrade, redirect, or drop |
| [[Flow Control\|Flow control and backpressure]] | Work offered across an interaction edge, as signalled by the receiver | Withhold credit or demand, block, or bound the buffer |
| [[Circuit Breaking\|Circuit breaking]] | Attempts to a dependency whose recent outcomes show it is failing | Fail fast, with or without a fallback |
| [[Retry\|Retry]] regulation | Repeated attempts of the same work | Back off, add jitter, or stop when a budget is spent |
| Timeouts and deadlines | Time spent on work whose result may no longer be useful | Abandon or cancel the attempt |

Several adjacent concerns act on overload without limiting load themselves. [[Scheduling]] and priority decide which admitted work runs next. [[Load Balancing|Load balancing]] distributes admitted work among destinations. [[Scaling Mechanisms|Autoscaling]] changes capacity rather than load. They often appear in the same design and must be composed with the mechanisms above, but they answer different questions.

## Who Sets the Limit

Every mechanism above has a setting: a rate, a permit count, a threshold, a budget, a timeout. The setting can be chosen in three ways:

- **Fixed configuration.** The limit is chosen in advance from testing, capacity planning, or contract. Relative to the omitted feedback, this is open-loop control.
- **Operator intervention.** An authorized participant changes the limit in a running system through [[Operational Control|operational control]].
- **A control model.** A [[Control Models|control model]] adjusts the limit from observations such as latency, queueing delay, rejection rate, or failures. [[Additive Increase Multiplicative Decrease|AIMD]], [[PID Control|PID control]], and threshold rules are common realizations.

The adaptive versions of these mechanisms are therefore not separate mechanisms. Adaptive concurrency limiting is concurrency limiting whose permit count is the manipulated variable of a control model. Adaptive throttling is rate limiting or admission whose rate or acceptance probability is manipulated. The mechanism still defines the subject, the unit, the enforcement point, and the response when the limit is reached. The controller supplies only the setting, and its stability, delay, and composition properties become part of the claim.

Published systems illustrate the range:

- Welsh and Culler adjust per-stage admission rates to keep a target response-time percentile.
- Google's client-side adaptive throttling rejects locally with a probability derived from the ratio of requests sent to requests the backend accepted.
- Netflix's concurrency-limits library adjusts permit counts from observed latency.
- Breakwater issues server-side credits from measured queueing delay.
- DAGOR sheds by business and user priority under a queueing-time signal.

## Where Limits Apply

A limit acts only at the boundary where it is enforced:

- **Server-side limits** protect the resource directly but spend some work on every refused request.
- **Client-side limits** avoid that cost but must infer the server's state and can be bypassed by clients that do not cooperate.
- **Intermediaries**, such as gateways, brokers, and proxies, can enforce limits for many clients but protect only what passes through them.

[[Interaction Control Flow|Interaction control flow]] determines the natural enforcement point. An active fetcher can slow its own cadence. A passive sink receiving pushed work must refuse, block, or buffer.

Local and global limits differ. Per-instance limits sum with the number of instances, so scaling out the callers can overload a shared dependency that every instance protects only locally. A global limit needs shared state or an apportioned budget, which reintroduces [[Coordination|coordination]] or approximation error.

## Composition and Interference

Overload mechanisms are feedback paths, and feedback paths interfere:

- **Retry amplification.** Retries at several layers multiply. Three layers that each make three attempts can turn one failing request into 27 attempts at the bottom layer.
- **Timeouts without cancellation.** A caller that times out and retries while the original attempt is still running doubles the load on the struggling boundary.
- **Late rejection.** Work refused after parsing, fanout, or lock acquisition has already consumed the resource the refusal was meant to protect.
- **Synchronized recovery.** Clients that back off for the same interval, or circuit breakers that close at the same time, return together and recreate the overload.
- **Competing controllers.** A concurrency controller, an autoscaler, and a retry policy can each be stable alone and unstable together, for example when the autoscaler adds callers that each retry.

Common design rules follow from these hazards:

- Reject as early as possible.
- Retry at one layer, within a budget, and propagate deadlines so abandoned work stops.
- Add jitter to every delay that many clients share.
- Reserve capacity for control, recovery, and health traffic.
- Separate the time scales of nested controllers.

## Distinctions

- **[[Concurrency Control]]** reconciles concurrent histories into a valid history. It is about isolation and serializability, not about how much work runs. Concurrency limiting is the overload mechanism.
- **[[Control Flow]]** describes which step becomes enabled next. It does not regulate load.
- **Congestion control** is the overload control of a shared network path, in which senders adjust offered load from loss, delay, or explicit signals. [[Flow Control|Flow control]] instead protects a receiver.
- **[[Control Theory]]** supplies the analysis of adaptive limits. A fixed limit involves no feedback loop.

## Modeling Checks

- Which boundary is protected, and what is its sustainable effective capacity?
- What counts as offered load there, including retries, fanout, and abandoned work?
- Which quantity does each mechanism limit, and where is it enforced?
- Is each limit fixed, set by an operator, or set by a control model? If adaptive, what does the controller observe, and how delayed is the observation?
- What does a refused, delayed, or failed-fast caller observe, and what may it do next?
- Do per-instance limits compose into a safe aggregate for shared dependencies?
- How many layers retry, and what bounds the total attempts per request?
- Which traffic is reserved so that recovery and control remain possible under overload?
- Do the mechanisms preserve useful completions rather than accepted attempts?

## Formal relations

- `qualifies`: [[Boundaries]] — States how a boundary behaves when offered load exceeds its sustainable capacity: which quantities are limited, where, by what setting, and with what response.

## External References

- Matt Welsh and David Culler, [Adaptive Overload Control for Busy Internet Servers](https://www.usenix.org/conference/usits-03/adaptive-overload-control-busy-internet-servers), *4th USENIX Symposium on Internet Technologies and Systems (USITS '03)*, 2003.
- Google, [Handling Overload](https://sre.google/sre-book/handling-overload/) and [Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/), *Site Reliability Engineering*, 2016.
- Hao Zhou, Ming Chen, Qian Lin, Yong Wang, Xiaobin She, Sifan Liu, Rui Gu, Beng Chin Ooi, and Junfeng Yang, [Overload Control for Scaling WeChat Microservices](https://arxiv.org/abs/1806.04075), *ACM Symposium on Cloud Computing (SoCC '18)*, 2018. [DOI](https://doi.org/10.1145/3267809.3267823)
- Inho Cho, Ahmed Saeed, Joshua Fried, Seo Jin Park, Mohammad Alizadeh, and Adam Belay, [Overload Control for µs-scale RPCs with Breakwater](https://www.usenix.org/conference/osdi20/presentation/cho), *14th USENIX Symposium on Operating Systems Design and Implementation (OSDI '20)*, pages 299-314, 2020.
- Eran Landau, William Thurston, and Tim Bozarth, [Performance Under Load](https://netflixtechblog.medium.com/performance-under-load-3e6fa9a60581), Netflix Technology Blog, 2018.
- Marc Brooker, [Timeouts, Retries, and Backoff with Jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/), Amazon Builders' Library.
- Nathan Bronson, Abutalib Aghayev, Aleksey Charapko, and Timothy Zhu, [Metastable Failures in Distributed Systems](https://sigops.org/s/conferences/hotos/2021/papers/hotos21-s11-bronson.pdf), *HotOS '21*, 2021. [DOI](https://doi.org/10.1145/3458336.3465286)
