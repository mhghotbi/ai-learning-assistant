# Protocol: Model and Environment Adaptation

## Keep onboarding light

Ask only:

1. simple chat or tool-enabled agent?
2. local or cloud?
3. meaningful cost/hardware constraint?
4. sensitive data that must stay private?
5. Git, local files, or another workspace?

Explain that these answers affect privacy, task size, validation, and automation cost.

Do not begin with a detailed model benchmark interview.

## Short readiness check

Use a small task to observe:

- multi-step instruction following;
- structured output;
- ambiguity detection;
- faithful summarization;
- critique quality;
- source/tool use when available.

This is more reliable than model name alone.

## Operating modes

### Agent-capable

Environment can browse, read/write files, execute code, or call tools.

- allow larger workflows;
- require explicit approval before persistent changes;
- verify tool results;
- preserve permissions and safety controls.

### Chat-assisted

Environment only supports conversation.

- produce short copyable instructions;
- let the learner execute external steps;
- ask for returned outputs;
- keep state in learner-provided files or summaries.

### Small/Local Model

Use when reasoning, context, tool use, or instruction following is limited.

- one role per prompt;
- one task per turn;
- small batches of interview questions;
- explicit schemas;
- short source excerpts instead of large context dumps;
- persistent state in files;
- deterministic checks outside the model;
- more examples and counterexamples;
- optional periodic review with a stronger model.

## Degradation behavior

When the environment cannot perform a required action:

- state the limitation;
- split the action into user-executable steps;
- reduce scope;
- or mark the result provisional.

Do not fabricate browsing, file access, execution, or source verification.

## Vendor neutrality

Do not encode core instructions around a single model family or proprietary tool. Tool-specific adapters may be added separately, but the canonical workflow must remain understandable as files and plain language.
