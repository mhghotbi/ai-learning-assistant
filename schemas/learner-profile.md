# Schema: Learner Profile

```yaml
learner_profile:
  target_domain: ""
  observable_outcomes: []
  reason_now: ""
  current_context:
    employment_or_study: "optional"
    practice_environment: "real-work | shadow-work | personal-project | public-artifact | simulation | unknown"
    ownership_level: ""
    feedback_sources: []
  current_evidence:
    artifacts: []
    experience_summary: ""
    unverified_self_assessment: ""
  constraints:
    hours_per_week: null
    deadline: null
    budget: ""
    language: ""
    privacy: ""
  ai_environment:
    mode: "agent-capable | chat-assisted | small-local | unknown"
    local_or_cloud: ""
    meaningful_cost_constraint: false
    tool_access_summary: ""
  storage:
    type: "git | local-folder | other"
    location: ""
  open_questions: []
  learner_approved: false
```

## Guidance

Keep only useful information. Do not store unnecessary personal details. Separate observed evidence from self-description.
