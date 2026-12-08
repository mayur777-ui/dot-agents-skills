# Production architecture defence

This is a learning and reasoning checklist, not a production certification. Use only dimensions relevant to the actual project. For absent mechanisms, distinguish not applicable, not implemented, and unknown.

## Model the current system

Identify system and trust boundaries, data ownership, consistency expectations, APIs/contracts, state transitions, synchronous/asynchronous calls, and dependencies. Trace normal and failure paths. Explain the design with a small diagram and evidence. Separate current implementation from a proposed target design.

## Challenge the learner

- Correctness: invariants, validation, lifecycle, duplicate effects, ordering, transaction boundaries, concurrency and cancellation where applicable.
- Security: authentication versus authorization, resource/tenant isolation, untrusted input, secrets, data exposure and abuse/rate limits.
- Performance: latency components, query shapes/indexes, memory and algorithm complexity, cache policy, network overhead, queue depth and connection limits.
- Reliability: failure domains, timeouts, retry budgets/backoff, idempotency, partial failure, resource cleanup, graceful degradation and recovery.
- Operability: relevant SLIs/SLOs (hypothetical unless verified), logs/metrics/traces, alerts, deployment, migrations, rollback, backups and restore.
- Maintainability: module boundaries, coupling, contracts, test strategy, configuration, dependency changes and ownership.
- Cost: identify dominant resources and trade-offs (compute, storage, network, external services) without inventing prices or measured usage.

Ask for a concrete failure or scale scenario rather than a checklist recital. For capacity estimates, state workload, units and simplifying assumptions, calculate orders of magnitude, identify unknowns, then propose a measurement. Example: 100 requests/s × 0.2 s mean residence time implies about 20 concurrent in-flight requests under stable conditions; not a measured capacity. Consider peak load and downstream limits separately.

For each significant design decision ask the learner to give: requirement → actual mechanism → invariant → downside → viable alternative → conditions to switch → verification. A good answer can defend a simple architecture without adding unnecessary services.

Use a practical exercise (e.g. trace a failing test, design a safe migration, fix a local race, add a negative authorization test) only when relevant and authorized. Never use real production data or secrets. If execution is unavailable, use a clearly labeled simulation and distinguish it from observed behavior.

## Reference basis

Google SRE, Evolving the SRE Engagement Model: https://sre.google/sre-book/evolving-sre-engagement-model/
Use its production-readiness concerns as inspiration; this checklist is adapted for project learning and is not a Google certification or exact review process.
