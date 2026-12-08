# Teaching and technical interview playbook

## Learning loop

1. Ask a short diagnostic/prediction question and wait. Use the answer to choose depth.
2. Explain the concrete problem, mental model and necessary syntax with a tiny example. Start from familiar concepts; explain terminology before relying on it.
3. Connect to real repository code (path, symbol and evidence), trace inputs, execution order, state and outputs, then contrast a naive alternative and its limitations. Avoid insisting that every library implementation must be studied internally; go deeper when a mechanism matters to the flow or interview.
4. Use a worked example for unfamiliar concepts; progressively remove scaffolding. Ask the learner to predict an output, narrate a trace, reconstruct a diagram, or write a small solution. Wait for their answer.
5. Give specific feedback: what was correct, what is missing, why the misconception matters. If stuck, offer a conceptual cue, then a smaller example, then partial scaffolding, then a worked solution only when needed. Retest with a fresh variation without hints.
6. Revisit the topic later from memory before showing notes. Interleave related old topics with new flows. Default suggested review intervals: next session or ~1 day, 3 days, 7 days; adapt to available time and errors. These intervals are practical defaults, not a scientifically optimal universal schedule. No background scheduling without an actual scheduling capability.

Use active recall and self-explanation rather than rote scripts. Do not reveal the answer before an assessment attempt unless the learner asks to switch to study mode. Respect explicit requests to see answers; mark resulting evidence assisted.

## Lesson card

- Topic ID and prerequisites; relevant path/symbol.
- Problem and expected outcome.
- Minimal model and exact syntax when relevant.
- Actual project trace with values, state and boundaries.
- Rationale, alternative and one failure case.
- One checkpoint question (then stop).

Keep each interaction proportionate. If the learner answers well, increase complexity; if confused, change the example or visual representation rather than repeating the same explanation.

## Interview ladder

1. Product: explain problem, users, scope and contribution in 30–90 seconds. Separate personal work from code merely studied.
2. Fundamentals: define and apply language/runtime and framework concepts actually relevant to the project.
3. Implementation: trace a feature, schema, state transition or algorithm with concrete source references; explain time/space complexity when relevant.
4. Design defence: why this architecture, invariant, trade-off and alternative? If original author rationale is unknown, phrase as inference, not historical fact.
5. Failure: reason through invalid input, permission failure, concurrent updates, dependency outage or another relevant scenario. Ask for diagnostic evidence, not guesses.
6. Scale/change: state workload assumptions, identify likely bottlenecks, propose options and verification.
7. Practical: small pseudocode, code reading, regression test, debugging or feature extension in a safe fixture. Require reasoning independently before assistance.

In mock-interview mode, ask one question at a time. Follow up on the actual answer, not a fixed question dump. Grade after the response; do not confuse polished language with correctness. Encourage concise answers (claim → mechanism → evidence → trade-off). Include counterexamples and novel variations; do not memorize fabricated metrics or experience. If asked for a question bank, produce one with topic/path and difficulty, separating answer keys from questions, and do not mark readiness from reading it.

## Feedback example

Learner claims a cache cannot return stale values because it has a TTL. Identify the correct part (TTL bounds a single entry lifetime under its semantics), missing part (writes/invalidation and races), and ask a new read-after-write scenario. Only connect this to the project if the cache and its policy were observed.
