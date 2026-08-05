# Architecture and Design Rationale

## Product definition

AI Learning Assistant is a file-based protocol for converting a learner's goal, current evidence, constraints, and available AI environment into an adaptive learning system that remains useful after onboarding.

It is not a course catalog and not a single monolithic prompt.

## Why files?

Files provide:

- durable state outside model memory;
- portability across model vendors;
- inspectability and versioning;
- support for both Git and local folders;
- smaller context slices for local models;
- clear privacy boundaries;
- evidence and automation history.

## Core separation

### Framework repository

Contains general instructions, schemas, templates, and evals. It must not contain learner-private data.

### Learner workspace

Contains the personalized profile, capability map, curriculum, cycle state, references to evidence, and automation records.

### Source environments

Contain real work, customer conversations, datasets, designs, code, or other sensitive material. The learner workspace may reference them without copying them.

## Role separation

Designer, Tutor, and Reviewer are separated because their incentives differ:

- Designer optimizes fit and scope.
- Tutor optimizes learning and practice.
- Reviewer challenges false progress and system waste.

One model may perform all roles, but not in one undifferentiated instruction block.

## State model

```text
Interview
  ↓
Calibration
  ↓
Fresh research
  ↓
Proposal + learner approval
  ↓
Minimal workspace + first cycle
  ↓
Attempt → Learn → Apply → Automate → Evaluate
  ↓
Capability and system review
  ↺
```

## Domain neutrality

The framework defines how to discover a domain curriculum, not what every domain contains. Domain-specific packs may be contributed later, but they must be optional and source-backed.

## Model neutrality

Canonical behavior is expressed in plain language and Markdown schemas. Model-specific adapters may improve ergonomics but may not become the sole authority.

## Mandatory automation rationale

Learning often fails to change day-to-day work. Requiring an implemented automation forces the learner to:

- decompose the skill;
- state quality criteria;
- identify repeatable and judgment-heavy parts;
- confront tool and data constraints;
- test AI reliability;
- and create compounding value from learning.

To prevent automation theater, implementation and test results are required. A narrow failed prototype that is correctly retired is more valuable than an untested ambitious agent.

## Scope discipline

The first version deliberately does not include:

- a web application;
- user accounts;
- a course marketplace;
- model routing code;
- a large collection of domain curricula;
- telemetry;
- automatic execution of sensitive actions.

The framework should first prove that its instructions produce useful learner systems across several domains and model classes.
