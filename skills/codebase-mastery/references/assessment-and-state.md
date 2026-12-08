# Assessment, checkpoints and readiness

## Topic-level rubric

Score each assessed dimension separately; use NA only with a reason. Unknown and blocked are not zero scores and cannot silently disappear from coverage.

| Score | Observable evidence |
| --- | --- |
| 0 | Assessed, cannot explain or major misconception |
| 1 | Recognizes concept or solves with substantial guidance |
| 2 | Explains basic mechanism but misses important detail, needs cue, or cannot transfer |
| 3 | Independently explains accurately and traces/applies it to an unfamiliar case, within scope |

Dimensions: concept/rationale, project-specific trace, transfer (prediction/change/failure), and engineering judgement when applicable. Capture prompt, brief answer summary, assistance level (none/cue/scaffold/solution), evidence and misconception. Assess a learner's answer, not the tutor's explanation. A fully assisted answer cannot earn independent status. One answer may support only the dimensions it actually demonstrates.

Statuses: NOT_ASSESSED, LEARNING, ASSISTED, INDEPENDENT, RETAINED, BLOCKED, DEFERRED. Use INDEPENDENT only when applicable dimensions score 3 with no assistance and there is evidence of a novel application. Use RETAINED after a later, unaided successful recall/transfer session; if revision or new evidence invalidates understanding, reopen the topic. Do not use a percentage unless denominator and status definition are shown; never average away a critical security/correctness gap.

## Session state template

Use a user-approved notes path outside source by default or return a copyable checkpoint. Do not commit notes or personal answers to a repository unless explicitly authorized. Do not store secrets, raw credentials or sensitive source in state. A chat checkpoint is sufficient if writing is not available.

- Repository, revision/branch and scope; target role, time budget, session date.
- Coverage ledger: core flows, inspected paths, remaining unknowns.
- Topic rows: ID | concept | priority | prerequisites | source path/symbol | status | rubric scores | latest evidence | assistance | next review | gaps.
- Practical exercises: task, learner's contribution, actual commands/results, unavailable verification.
- Interview log: question, answer summary, grade, follow-up, misconception.
- Current lesson, next task and review queue.
- Revision changes and affected topics to reassess.

On resume, recover the checkpoint if available; ask only for missing state. Check revision and relevant diffs or mark revision unknown; do not discard valid learning automatically but revalidate changed behavior. Never pretend persistence succeeded when no write occurred.

## Scoped readiness gate

Report READY WITHIN SCOPE only if all are demonstrated:
- All P0 topics and agreed core workflows are at least INDEPENDENT; no P0 blocked or unassessed.
- Learner reconstructs core architecture and traces at least one significant path independently, including failure behavior.
- Learner defends key design decisions, security and correctness invariants and a relevant novel scale/failure scenario with explicit assumptions.
- At least one relevant practical exercise is completed independently. Record actual execution if possible; if the exercise requires execution and it is unavailable, gate stays provisional.
- At least one delayed unaided recall/transfer check for each P0 topic has succeeded (RETAINED).
- A mock interview samples across the agreed scope, with material misconceptions resolved through new questions.

Otherwise report NOT YET DEMONSTRATED or PROVISIONAL (if execution/source access or delayed recall is blocked) and list missing criteria, coverage, and next checks. A learner may request an expedited prep plan; report gaps rather than lowering the gate. Readiness is not a guarantee of interview success or of production software quality.

## Design sources

- Agent Skills specification: https://agentskills.io/specification
- Authoring practices: https://agentskills.io/skill-creation/best-practices
- OpenAI, Testing Agent Skills Systematically with Evals: https://developers.openai.com/blog/eval-skills
- Dunlosky et al., Improving Students' Learning With Effective Learning Techniques: https://doi.org/10.1177/1529100612453266
- Donoghue and Hattie, A Meta-Analysis of Ten Learning Techniques: https://doi.org/10.3389/feduc.2021.581216

The scoring rubric, priorities and gate are design choices for this skill, not validated psychometric instruments. Retrieval practice and spaced review are research-informed; efficacy of this particular skill requires evaluation.
