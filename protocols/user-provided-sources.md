# Protocol: Learner-Provided Sources

## Objective

Treat sources selected by the learner as first-class inputs to learning-system design without assuming that they are complete, current, authoritative, or fully accessible.

A learner-provided source may be a book, course, syllabus, article, paper, website, repository, documentation set, video or transcript, job description, competency framework, notes, or any readable file.

## Low-friction intake

Ask one concise question during onboarding:

> آیا منبع مشخصی هست که می‌خواهی مسیر یادگیری حتماً آن را بررسی یا لحاظ کند؟ می‌توانی عنوان، نویسنده، لینک یا فایلش را بدهی. این سؤال مهم است چون ممکن است بخواهی مسیر با یک کتاب، دوره، استاندارد یا منبع مورداعتمادت هماهنگ شود.

Do not request a long source inventory. If the learner has sources, collect only:

- title or identifying description;
- author, publisher, edition, version, or date when known;
- URL or uploaded file when available;
- why the learner values it;
- desired role: curriculum spine, supporting reference, required course material, practice source, or "unsure".

## Supported access modes

### 1. Uploaded or local file

If the agent environment can read the file, inspect the parts necessary to understand its structure, claims, prerequisites, exercises, and relevance. Use the environment's available file readers and respect its file-size and format limits.

### 2. URL

Open the URL when tools permit. Record the exact page, version, and access date. Follow linked sections only when needed for curriculum design.

### 3. Title or citation only

Identify the exact source before using it. Resolve ambiguity around edition, author, similarly named works, course versions, or translations. Inspect official descriptions, table of contents, abstracts, public documentation, or legally accessible excerpts.

Do not claim to have read the full source when only metadata, summaries, a table of contents, or excerpts were accessible.

### 4. Pasted excerpt or learner notes

Treat the material as a partial source. Distinguish the original author's claims from the learner's interpretation. Ask for additional sections only when they materially affect the roadmap.

### 5. Unsupported or inaccessible source

Explain the limitation and ask for the smallest useful alternative: file upload, table of contents, syllabus, selected chapter, transcript, screenshots, or learner summary. Keep the access status `partial`, `inaccessible`, or `unverified`, as appropriate.

## Source analysis

For each material source, extract only what is useful for learning design:

1. Exact identity and version.
2. Source type, intended audience, and assumed prerequisites.
3. Claimed learning outcomes or competencies.
4. Topic and capability coverage.
5. Sequence and dependency assumptions.
6. Practice, projects, assessments, and feedback model.
7. Stable fundamentals versus time-sensitive material.
8. Evidence quality, authority, context, and likely bias.
9. Alignment with the learner's goal, current evidence, target depth, time, and practice environment.
10. Gaps, outdated sections, unnecessary depth, and missing transfer or automation opportunities.

Do not reproduce long copyrighted passages. Prefer structured notes, short compliant excerpts, section references, and paraphrase.

## Integration decisions

Assign one or more explicit roles:

- `spine` — primary sequence for part of the roadmap;
- `required` — externally mandated source, such as a course or exam syllabus;
- `reference` — consulted when relevant;
- `practice` — provides exercises, cases, datasets, or projects;
- `enrichment` — useful but not required;
- `deferred` — valuable later, not now;
- `excluded` — not aligned, unreliable, redundant, outdated, or too deep.

A learner preference is important evidence, not automatic proof that the source should define the whole curriculum. When the source conflicts with current authoritative evidence or the learner's goal, explain the conflict and request a decision when the trade-off belongs to the learner.

## Freshness and supplementation

Learner-provided material does not replace the current-domain research protocol.

- Preserve strong stable fundamentals even when old.
- Verify volatile claims, tools, standards, laws, platform behavior, and AI practices against current authoritative sources.
- Supplement missing capabilities or evidence.
- Mark sections that are retained for historical or conceptual value but are no longer operational guidance.

## Roadmap traceability

The curriculum proposal must show:

- which sources were considered;
- what access level was achieved;
- what was included, supplemented, deferred, or excluded;
- which capabilities or cycles each source influenced;
- why those decisions were made;
- unresolved source questions.

After approval, keep this mapping in the learner workspace's source register. Do not copy the source itself into the workspace unless the learner has the right to do so and explicitly chooses that location.

## Privacy and safety

Before reading an uploaded file, consider whether it contains private, employer, customer, student, health, financial, or proprietary data. Use the approved storage and model environment. Do not upload private material to an external service merely for convenience.

## Required output

Use `schemas/source-record.md` for each material source. The designer should summarize source effects inside `schemas/curriculum-proposal.md`; the full register may be created only after workspace approval.
