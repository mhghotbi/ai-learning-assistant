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
  learner_provided_sources:
    has_sources: false
    sources:
      - id: "SRC-001"
        title: ""
        creator_or_author: ""
        input_mode: "uploaded-file | local-file | url | title-only | citation | pasted-excerpt | learner-notes"
        requested_role: "spine | required | reference | practice | enrichment | unsure"
        reason: ""
        access_status: "full | substantial | partial | metadata-only | inaccessible | unverified"
    source_privacy_boundary: ""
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
    can_read_user_files: false
  storage:
    type: "git | local-folder | other"
    location: ""
  open_questions: []
  learner_approved: false
```

## Guidance

Keep only useful information. Do not store unnecessary personal details. Separate observed evidence from self-description.

Do not embed copyrighted source content or sensitive files in the profile. Use source identifiers and `schemas/source-record.md` for detailed analysis.
