# Protocol: Learning-to-Automation

## Purpose

Turn a demonstrated portion of the learned skill into a reusable AI-assisted workflow without automating away the judgment being learned.

Automation is optional. Propose one only when a task repeats, the learner can judge its output, and automating it does not remove the judgment being learned. A cycle may close without one.

## Entry criteria

Before choosing the automation target, the learner must be able to do at least one of the following:

- perform the task manually with an explicit quality standard;
- critique a result and identify failure modes;
- explain which decisions require human judgment;
- provide representative examples or test cases.

If these conditions are not met, narrow the automation to a simpler subtask or skip it.

## Automation ladder

Choose the lowest level that is executable and useful.

### Level 1 — Reusable AI workflow

- structured prompt or instruction file;
- explicit input/output format;
- rubric;
- test cases;
- manual execution in a chat or local model.

### Level 2 — File-based or no-code workflow

- reusable folder structure;
- form, spreadsheet, or template;
- AI-assisted processing step;
- repeatable run instructions.

### Level 3 — Script or CLI

- local script;
- open-source/local model or low-cost API when needed;
- validation and error handling;
- no persistent infrastructure required.

### Level 4 — Semi-automated workflow

- multiple stages;
- structured outputs;
- scheduled or event-driven execution;
- human review before consequential action.

### Level 5 — Tool-using agent or operational automation

- controlled tool access;
- permission boundaries;
- monitoring;
- versioning;
- recovery and rollback;
- cost and reliability controls.

Do not climb the ladder unless the lower level is inadequate.

## Tool selection principles

1. Prefer free, local, open-source, or already available tools first.
2. Paid cloud services require a clear quality, usability, or reliability advantage.
3. Do not assume the learner can run large local models.
4. Match the workflow to the available model, not to a preferred vendor.
5. Keep exportable files and vendor-neutral schemas where practical.
6. Avoid irreversible vendor lock-in during early learning cycles.

Possible tools include simple chat interfaces, local runners, open models, spreadsheets, shell scripts, Python, JavaScript, no-code tools, and free tiers. Specific tools must be researched at time of use because availability and capabilities change.

## Automation specification

Every automation record must include:

- problem and user;
- manual baseline;
- repeated subtask being automated;
- explicit non-goals;
- inputs;
- outputs;
- model/tool requirements;
- human judgment boundary;
- privacy boundary;
- expected benefit;
- test cases;
- acceptance criteria;
- known failure modes;
- recovery path;
- approximate cost;
- version;
- owner;
- review date.

Use `schemas/automation-record.md`.

## Evaluation

Minimum evaluation:

1. at least three representative test cases;
2. at least one adversarial or edge case;
3. comparison to the manual baseline or explicit rubric;
4. record of false positives, false negatives, omissions, or unsafe output;
5. time/cost comparison where relevant;
6. learner review of whether the output is independently judgeable.

## Human checkpoints

Place review before:

- sending messages;
- publishing content;
- modifying production systems;
- changing customer or employee records;
- spending money;
- making high-stakes recommendations;
- deleting or overwriting evidence;
- decisions the learner is not authorized to make.

## Completion decisions

At cycle review choose one:

- `Keep` — useful and sufficiently reliable;
- `Improve` — value exists but tests reveal fixable weakness;
- `Replace` — boundary or tool choice is wrong;
- `Retire` — not useful, too risky, too expensive, or no longer repeated.

A failed automation can still be a valid learning outcome if it was implemented, tested, and retired for evidence-based reasons.
