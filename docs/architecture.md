# Architecture and Design Rationale

## Product definition

AI Learning Assistant is a file-based protocol for turning a learner's goal, current evidence, constraints, sources, and AI environment into an adaptive learning system.

It is not a course catalog, a standardized test, or one monolithic prompt.

## Why files?

Files provide:

- durable state outside model memory;
- portability across model vendors;
- inspectability and versioning;
- support for Git and local folders;
- smaller context slices for local models;
- clear privacy boundaries;
- learning, source, and automation history.

## Core separation

### Framework repository

Contains general instructions, schemas, templates, and evals. It must not contain learner-private data.

### Learner workspace

Contains the personalized profile, capability map, curriculum, cycle state, references to evidence, source records, and automation records.

### Source environments

Contain real work, private files, customer conversations, datasets, designs, code, or other sensitive material. The learner workspace may reference them without copying them.

## Role separation

- Designer optimizes fit, scope, and sequencing.
- Tutor optimizes learning, practice, and transfer.
- Reviewer challenges false progress, stale assumptions, and unused complexity.

One model may perform all roles, but not in one undifferentiated instruction block.

## State model

```text
Interview
  ↓
Calibration blueprint + probes
  ↓
Domain and source research
  ↓
Capability map + application paths
  ↓
Proposal + learner approval
  ↓
Minimal workspace + first cycle
  ↓
Attempt → Learn → Apply → Automate → Evaluate
  ↓
Capability, source, structure, and automation review
  ↺
```

## Domain neutrality and its limit

The framework defines how to discover and run a learning system; it does not guarantee that every domain has an agreed capability structure or valid assessment standard.

The Designer classifies the domain as:

- `structured` — reference frameworks and assessment criteria are relatively clear;
- `partially structured` — credible frameworks exist but disagree or leave gaps;
- `weakly structured` — capability boundaries and quality judgments are highly context-dependent.

In weakly structured domains, capability judgments are provisional. The system provides disciplined research, practice, and evidence tracking, not psychometric validation.

## Capability structure

The capability map has three views:

1. capability status and target depth;
2. sparse relationships that affect sequencing or remediation;
3. application paths that show what the learner will be able to do.

Only three relationships are allowed:

- `required-for`;
- `supports`;
- `co-learn`.

This is intentionally not a full knowledge graph. Application paths are the primary learner-facing view.

## Calibration rationale

A small blueprint makes assessments more consistent across agents and models without turning onboarding into an exam system.

Calibration uses 3–5 probes, at least two depths, and one transfer or ambiguity probe. It records error patterns and uncertainty rather than relying on one total score.

`I do not know`, `I am unsure`, and `I need more information` are valid signals. Confident answers beyond available evidence are treated as a judgment problem.

## Mandatory automation rationale

Requiring an implemented automation forces the learner to:

- decompose the skill;
- state quality criteria;
- separate repeatable steps from human judgment;
- test AI reliability;
- and create reusable value from learning.

A narrow failed prototype that is correctly retired is more valuable than an untested ambitious agent.

## Schema liveness contract

Every new field, table, or file must have:

- a writer;
- a reader;
- a decision it changes.

If one is missing, the structure should not be added. If a structure repeatedly fails to affect a cycle, proof, or decision, the Reviewer should simplify or remove it.

Markdown has no compiler to detect dead fields, so review is the enforcement mechanism.

## Scope discipline

The first version deliberately does not include:

- a web application;
- user accounts;
- a course marketplace;
- psychometric scoring claims;
- model routing code;
- a large collection of domain curricula;
- a graph database or visualization engine;
- telemetry;
- automatic execution of sensitive actions.

The framework should first prove that its instructions produce useful learner systems across several domains and model classes.
