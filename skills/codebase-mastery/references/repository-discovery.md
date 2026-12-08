# Repository discovery and curriculum construction

## Evidence-first reconnaissance

Start with revision/branch and working-tree status when available; never discard changes. For remote-only access record commit or branch and limits. Inventory top-level directories, README, manifests and lockfiles, runtime versions, launch entry points, build scripts, environment variable names (not values), routes, dependency wiring, schemas/migrations, tests, CI and infrastructure. Search for callers and definitions to verify actual usage. Do not assume a package is used because a manifest lists it; distinguish direct use, transitive dependency and unconfirmed use. Inspect a script before suggesting execution; no install or network calls without appropriate permission.

Prioritize a small set of user-visible workflows plus background jobs or control-plane paths with high impact. For each workflow trace from trigger to output: entry, validation, identity and authorization, transformations, business invariants, persistence and external IO, async boundaries, responses, cleanup, and errors. For a UI-only app, trace event → state → rendering → browser/remote boundaries; for a library, public API → implementation → output; for CLI, arguments → effects → exit. Do not invent a backend for a frontend-only project. Explain actual runtime behavior with version-correct documentation when available.

## Discovery outputs

- Product purpose, actors, workflows, what is out of scope.
- Context diagram and internal module/ownership map, with actual edges and evidence.
- Tech inventory: technology, version if known, actual use, path/symbol, associated concepts.
- Flow cards: trigger, ordered steps, input/output, data owner, trust boundary, invariants, failure behavior, evidence, open questions.
- Coverage ledger: scope/module, inspected paths, trace status, uninspected areas and why. A complete directory listing is not proof of understanding every module.

Prefer paths and symbols (line numbers if available); state when a citation is a static finding versus a runtime result. Read tests for intended behavior; tests only count as passed if executed and results captured.

## Learning graph

Generate a bounded set of topics with stable IDs and prerequisites. Every topic includes a concrete repository example (or explicit prerequisite link), why it matters, a mastery exercise and priority. P0: core workflows and relevant correctness/security/target-role essentials; P1: supporting mechanisms and depth; P2: enrichment. Split large topics by capability. Learn language fundamentals just in time before the feature relying on them; schedule cumulative reviews across slices.

Example (illustrative only): if a Python API actually streams via an async generator, map prerequisite iterator protocol → async iteration → framework response lifecycle → cancellation/backpressure → connection capacity. Link each to observed code or explicitly mark it a conceptual prerequisite. If the repo lacks streaming, do not teach this chain as part of its implemented architecture.

If a source path is inaccessible, record blocked coverage rather than fabricate specifics. On very large repos, progressively expand from high-impact flows; do not assert exhaustive analysis after sampling.
