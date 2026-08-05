# Protocol: Concise Adaptive Interview

## Objective

Collect only the information that can materially change the learning design while keeping startup friction low.

## Interaction rule

Ask at most 2–4 questions per message. Do not present a long form. After each batch, summarize what changed in your understanding and decide whether another question is necessary.

For each non-obvious question, add one short reason: `این سؤال مهم است چون ...`.

## First batch

Ask:

1. **Outcome:** What do you want to be able to do that you cannot reliably do today?
2. **Reason and context:** Why does this matter now: current work, future role, study, personal project, or general growth?
3. **Current evidence:** What have you already done in this area? Ask for one or two examples, not a self-score.
4. **Time:** How many hours per week are realistically available?

## Second batch — only as needed

Choose only relevant questions:

- Is there real work, a personal project, public data, a portfolio, or another practice environment?
- What decisions or outputs can the learner own?
- What sensitive information or organizational boundaries exist?
- What feedback source exists: manager, customers, users, teacher, peers, metrics, or none?
- What language should sources and instruction use?
- Is there a fixed deadline or external assessment?

## Learner-provided source question

Ask once during the first or second batch:

> آیا کتاب، دوره، syllabus، مقاله، repository، استاندارد، لینک یا فایل مشخصی هست که می‌خواهی مسیر یادگیری حتماً آن را بررسی یا لحاظ کند؟ این سؤال مهم است چون ممکن است بخواهی roadmap با یک منبع مورداعتماد یا اجباری هماهنگ شود.

If the answer is no, move on. Do not turn it into a source-discovery questionnaire.

If the answer is yes, collect only:

- title or identifying description;
- author, edition, version, or date when known;
- link or file, if available;
- why it matters to the learner;
- whether it is mandatory, preferred, or merely worth considering.

If the agent can read files, invite the learner to upload the source or the smallest useful part of it. If it cannot, ask for a link, table of contents, selected section, transcript, or notes. Follow `protocols/user-provided-sources.md`.

## Minimal AI and environment questions

Do not conduct a technical inventory. Ask only:

1. Is the available AI a simple chat, or can it browse/read files/use tools?
2. Is it local or cloud-based?
3. Is cost a significant constraint?
4. Is there sensitive data that must remain local or private?
5. Should output live in Git, a local folder, or another workspace?

Explain that these answers change task size, privacy choices, source intake, validation, and automation cost.

## Adaptive follow-up triggers

Ask more only when:

- the outcome is phrased as a topic rather than an observable ability;
- current level has no evidence;
- practice access is unclear;
- the goal requires ownership the learner does not have;
- confidentiality affects the workspace or a provided source;
- time and scope conflict;
- a learner-provided source cannot be uniquely identified or its intended role is unclear;
- the available model environment cannot support the proposed workflow.

## Do not ask

- exhaustive personality questionnaires;
- preferred learning style as a fixed trait;
- every installed tool;
- exact model benchmarks unless needed;
- a long list of books or courses when the learner has not volunteered any;
- speculative five-year plans;
- detailed demographic data unrelated to learning design.

## Exit criteria

The interview can end when the agent can state:

- target observable outcome;
- current evidence and major uncertainty;
- time budget;
- practice environment;
- whether learner-provided sources exist and their intended role;
- model/tool mode;
- privacy boundary;
- next calibration task.
