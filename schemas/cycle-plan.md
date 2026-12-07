# Schema: Cycle Plan

```yaml
cycle:
  id: ""
  status: "proposed | active | review | complete"
  duration: ""
  weekly_time_budget: ""
  primary_capability: ""
  application_path: "" # optional
  prerequisites_checked: []
  target_depth: "" # optional
  learning_mode: "Foundations | Guided Growth | Accelerated Growth" # optional
  context: ""
  baseline:
    task: ""
    result_reference: ""
    observed_gaps: []
  learning:
    learner_provided_source_ids: []
    source_sections_used: []
    supplementary_current_sources: []
    exercises: []
    quality_rubric: []
  application:
    observable_outcome: ""
    artifact: ""
    environment: ""
    ownership_boundary: ""
    feedback_source: ""
  transfer_test: # optional
    task: ""
    pass_criteria: []
  automation: # optional
    target: ""
    level: 1
    record: ""
  review: # include only what applies
    evidence_record: ""
    capability_decision: ""
    relationship_or_path_changes: []
    source_integration_decisions: []
    automation_decision: ""
    next_cycle_proposal: ""
```
