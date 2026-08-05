# Schema: Capability Map

The map has three small parts. Do not turn it into a complete knowledge graph.

## 1. Capabilities

| Capability | Why it matters | Current demonstrated depth | Target depth | Learning mode | Evidence | Confidence | Gap/failure pattern | Next proof |
|---|---|---|---|---|---|---|---|---|
| Example |  | Awareness | Execution | Guided Growth |  | Low |  |  |

## 2. Sparse relationships

Use relationships only when they change sequencing, remediation, or cycle design.

| Earlier capability | Relation | Later capability | Confidence | Basis | Why this relationship exists |
|---|---|---|---|---|---|
| Example A | required-for | Example B | Medium | authoritative source | B assumes the model taught in A. |

Allowed relations:

- `required-for` — without the earlier capability, the learner cannot credibly reach the target depth of the later capability;
- `supports` — the earlier capability improves learning or execution but is not a blocker;
- `co-learn` — the capabilities are best practiced in one context or cycle; neither is a prerequisite.

Rules:

- Every relationship needs a one-sentence rationale.
- Record confidence as `Low`, `Medium`, or `High`.
- Record the basis, such as `official framework`, `authoritative source`, `practitioner consensus`, `learner evidence`, or `agent inference`.
- Keep the graph sparse. By default, use no more than roughly 1.5 relationships per active capability. Exceed this only when additional relationships clearly change a decision.
- `required-for` relationships must not contain a cycle.
- Self-loops are not allowed.
- Low-confidence relationships remain assumptions and must not silently force a long curriculum.

## 3. Application paths

Application paths answer: “What useful thing will the learner be able to do?”

| Observable outcome: “You can…” | Capability path, usually 3–5 items | Proof or artifact | Why this matters now |
|---|---|---|---|
| Example outcome | A → B → C | artifact + transfer test |  |

Prefer a few useful paths over a complete graph. A capability may appear in more than one path.

## Allowed depths

- Awareness
- Conversation
- Critique
- Decision
- Execution
- Teach/Systematize

## General rules

- Do not infer target depth from topic importance alone.
- Do not infer current depth from title or years of experience alone.
- Record `Unknown` when evidence is insufficient.
- Use different learning modes for different capabilities when needed.
- Revisit the map after every cycle, but change only entries supported by evidence.
- Designer writes the initial map; Tutor reads it for sequencing and prerequisite gaps; Reviewer updates or removes unsupported relationships and paths.
- If a relationship or path does not affect a cycle, exercise, proof, or decision after repeated use, simplify or remove it.
