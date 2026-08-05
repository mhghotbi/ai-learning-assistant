# Schema: Learner-Provided Source Record

```yaml
source_record:
  id: "SRC-001"
  title: ""
  creator_or_author: ""
  source_type: "book | course | syllabus | article | paper | website | repository | documentation | video | transcript | job-description | framework | notes | file | other"
  edition_or_version: ""
  publication_or_release_date: null
  language: ""
  learner_reason: ""
  learner_requested_role: "spine | required | reference | practice | enrichment | unsure"

  input:
    mode: "uploaded-file | local-file | url | title-only | citation | pasted-excerpt | learner-notes"
    location_or_reference: ""
    sensitive: false
    approved_environment: ""

  access:
    status: "full | substantial | partial | metadata-only | inaccessible | unverified"
    inspected_parts: []
    access_date: null
    limitations: []

  analysis:
    intended_audience: ""
    prerequisites: []
    claimed_outcomes: []
    capabilities_covered: []
    sequence_assumptions: []
    practice_and_assessment: []
    stable_fundamentals: []
    volatile_claims_requiring_verification: []
    strengths: []
    gaps: []
    possible_biases_or_context_limits: []
    source_quality: "high | medium | low | unknown"
    source_quality_reason: ""

  learner_fit:
    goal_alignment: "high | medium | low | unknown"
    level_fit: "foundational | appropriate | advanced | mixed | unknown"
    time_fit: ""
    practice_fit: ""

  curriculum_integration:
    decision: "spine | required | reference | practice | enrichment | deferred | excluded"
    capabilities_or_cycles_influenced: []
    included_sections: []
    supplemented_sections: []
    deferred_sections: []
    excluded_sections: []
    rationale: ""

  current_verification:
    checked_against: []
    conflicts_or_updates: []
    freshness_status: "verified | partly-verified | not-required | not-verified"

  open_questions: []
  learner_approved_integration: false
```

## Guidance

- Never claim `full` access unless the complete source was actually available and inspected to the degree needed.
- Keep source identity and curriculum influence traceable.
- Do not copy copyrighted or sensitive content into this record; store analysis and references.
- One source may influence several capabilities without becoming the roadmap spine.
