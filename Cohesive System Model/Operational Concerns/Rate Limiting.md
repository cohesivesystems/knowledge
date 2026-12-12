---
realm: Operational Concerns
kind: operational-concern
created: 2026-06-24
updated: 2026-12-11
aliases:
  - Rate Limit
  - Rate Limits
  - Throttling
---

# Rate Limiting

Rate limiting constrains how quickly work may be accepted, dispatched, delivered, or processed by a declared subject at a declared [[Boundaries|boundary]].

Rate limiting protects observers, entities, dependencies, brokers, and storage systems from overload, and it allocates a shared capacity fairly among subjects. It is one of the [[Overload Control|overload-control]] mechanisms.

A rate limit should define:

- The subject being limited, such as identity, observer, tenant, entity, route, queue, or dependency.
- The unit counted, such as requests, bytes, messages, or cost units.
- The window or budget, including any allowed burst.
- The response when the limit is exceeded.
- Whether delayed work preserves ordering.
- Whether retries are allowed and how they are scheduled.

## Throttling and Exceeded-Limit Responses

A limit can respond to excess work in several ways:

- **Delay or pace.** Hold the work and release it at the permitted rate. This is the narrow meaning of *throttling*: the work proceeds, but more slowly.
- **Queue.** Admit the work into a bounded buffer that drains at the permitted rate. The buffer needs its own bound, expiry, and overflow policy.
- **Reject.** Refuse the work and tell the caller when it may try again. HTTP uses status 429 (Too Many Requests) with an optional `Retry-After` header.
- **Shed or degrade.** Drop lower-priority work or serve a cheaper result under a weaker contract. See [[Admission Control and Load Shedding|admission control and load shedding]].

Usage of "throttling" varies. Many service APIs say a request was throttled when it was rejected with a rate-limit error, not delayed. A model should state which response it means rather than relying on the word.

Delaying and queueing keep the work but add latency, and they hold resources while the work waits. Rejecting frees those resources immediately but moves the decision about what to do next to the caller, whose [[Retry|retry]] behavior then determines whether the rejection reduces load or only postpones it.

## Algorithms

Common algorithms differ in how they treat bursts:

- **Fixed window.** Count arrivals per calendar window, such as per minute. Simple, but a caller can send up to twice the limit across a window boundary.
- **Sliding window.** Count arrivals over the most recent interval, either exactly from a log of arrival times or approximately by weighting adjacent fixed windows.
- **Token bucket.** Tokens accumulate at rate $r$ up to a capacity $b$, and each unit of work consumes a token. The long-run rate is bounded by $r$, and bursts of up to $b$ are allowed after idle periods.
- **Leaky bucket.** As a meter, it is equivalent to a token bucket. As a queue, it releases work at a constant rate, which paces the output and removes bursts at the cost of delay.
- **Generic cell rate algorithm (GCRA).** A form of the leaky-bucket meter that tracks a single theoretical arrival time per subject instead of a token count. It originated in ATM networks and is used for compact per-subject limits.

The choice of algorithm is a choice of what burst behavior the limit promises. It does not change the subject, unit, or response, which the policy must state separately.

## Distributed Limits

A limit enforced independently on each instance admits up to the per-instance limit times the number of instances. Scaling out the enforcing tier therefore raises the effective limit unless the budget is redivided.

An exact global limit requires shared state, such as a central counter or a partitioned store keyed by subject, and every admission decision then depends on [[Coordination|coordination]] with that state. Approximate schemes divide the budget among instances, synchronize counts periodically, or route each subject to a single enforcing instance. They trade accuracy, especially during instance churn, for local decisions.

## Rate Versus Concurrency

A rate limit bounds arrivals per unit of time. It does not respond to latency: when a protected dependency slows down, the same rate of arrivals produces more work in progress. [[Concurrency Limiting|Concurrency limiting]] bounds the work in progress directly, and by [[Queueing Theory|Little's law]] its throughput bound falls automatically as latency rises. Rate limits are well suited to time-based budgets and fairness across subjects. Concurrency limits are well suited to protecting a resource whose latency varies. Many systems use both.

## Related Controls

Rate limiting often appears with [[Flow Control|flow control and backpressure]], retry, queueing, and [[Admission Control and Load Shedding|admission control]]. A rate limit applies a declared time-based policy or budget; flow control adapts admission or offered work to capacity. They may regulate the same edge without becoming the same concern.

[[Interaction Control Flow|Interaction control flow]] determines which participant has a natural enforcement point. An active driver can reduce fetch cadence or batch size before pushing to a constrained sink. A passive sink in a sender-driven path may instead need to refuse, shed, block, or admit into a bounded queue. The control-flow role does not choose the rate policy; it determines where that policy can regulate progress.

## Adaptive Form

A rate limit may be static, changed by an operator through [[Operational Control|operational control]], or the manipulated variable of a [[Control Models|control model]]. [[Additive Increase Multiplicative Decrease|AIMD]] or [[PID Control|PID control]] can adjust it from capacity observations, but the controller algorithm does not define the limit's subject, window, budget, or exceeded-limit response.

Google's client-side adaptive throttling is an example. Each client tracks the requests it sent and the requests the backend accepted over a recent interval, and rejects new requests locally with a probability that rises as the two diverge. The client thus stops spending the backend's capacity on requests the backend would refuse.

## Modeling Checks

- Which subject is limited, in which unit, and over which window or budget?
- What burst does the algorithm allow, and does the policy intend it?
- What happens to excess work: delay, queue, reject, shed, or degrade?
- What does a rejected caller observe, and when may it retry?
- Is the limit per instance or global, and how does it change as the enforcing tier scales?
- Is the protected resource limited by arrivals or by work in progress?

## Formal relations

- `refines`: [[Overload Control]] — Gives the overload mechanism that bounds arrivals per unit of time for a declared subject, together with its burst allowance and exceeded-limit response.

## External References

- Gregor Hohpe, [Control Flow—The Other Half of Integration Patterns](https://www.enterpriseintegrationpatterns.com/ramblings/queues_control_flow.html), 2024.
- IETF, [RFC 6585: Additional HTTP Status Codes, Section 4, "429 Too Many Requests"](https://www.rfc-editor.org/rfc/rfc6585.html#section-4), 2012.
- IETF, [RFC 9110: HTTP Semantics, Section 10.2.3, "Retry-After"](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.3), 2022.
- Google, [Handling Overload](https://sre.google/sre-book/handling-overload/), *Site Reliability Engineering*, 2016.
