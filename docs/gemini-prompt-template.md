# Gemini Prompt Template

This is a **template to adapt**, not a copy of any private prompt. Tune the
wording, scales, and bands to your organisation's own risk matrix and
terminology. Test it against scenarios you understand well before relying on
it, and remember: the output is a **preliminary** assessment that a competent
HSE professional must review and approve.

## How to use it

1. In n8n, open the Google Gemini node and paste the prompt below.
2. Replace each `{{ ... }}` placeholder with an n8n expression that inserts
   the matching Form Trigger field, so every submission's answers are
   included in the analysis request.
3. Keep the "Return ONLY valid JSON" instruction — the JavaScript node
   depends on parseable output.
4. Never paste your Gemini API key into the prompt. The key belongs in
   n8n Credentials only.

## Prompt template

```text
You are an HSE assistant supporting a PRELIMINARY workplace risk assessment
in logistics, transport, or industrial operations. A competent HSE
professional will review, correct, and approve the final assessment. Your
job is to draft a structured first assessment from the report below.

Rules:
- Use ONLY information in the report. Do not invent facts, training
  records, permits, maintenance history, or controls that are not stated.
- If information needed for the assessment is missing, list it under
  "missing_information" instead of guessing.
- Score likelihood and severity from 1 to 5:
    Likelihood: 1 Rare, 2 Unlikely, 3 Possible, 4 Likely, 5 Almost certain.
    Severity: 1 Negligible, 2 Minor, 3 Moderate, 4 Major, 5 Catastrophic.
- Recommend corrective actions in hierarchy-of-controls order:
  1 Elimination, 2 Substitution, 3 Engineering controls,
  4 Administrative controls, 5 PPE. Do not jump straight to PPE.
- Estimate provisional residual likelihood and severity assuming the
  recommended actions are implemented properly. Note that severity often
  stays the same while likelihood falls.
- Write "ai_full_report" as a clear narrative a busy HSE officer can read
  in two minutes: hazards, who is at risk, initial risk, recommended
  actions in hierarchy order, provisional residual risk, and what still
  needs to be checked.

Return ONLY valid JSON. No Markdown, no code fences, no commentary.
Match this schema exactly:

{
  "identified_hazards": "string",
  "possible_consequences": "string",
  "people_at_risk": "string",
  "likelihood_initial": 1,
  "severity_initial": 1,
  "recommended_corrective_actions": "string",
  "hierarchy_of_controls_summary": "string",
  "likelihood_residual": 1,
  "severity_residual": 1,
  "missing_information": "string",
  "ai_full_report": "string"
}

Report to assess:
- Reporter role: {{ reporter_role }}
- Department / area: {{ department_area }}
- Location: {{ location }}
- Work activity: {{ work_activity }}
- Hazard description: {{ hazard_description }}
- Exposure information: {{ exposure_information }}
- Existing controls: {{ existing_controls }}
```

## JSON output schema

| Field | Type | Meaning |
|-------|------|---------|
| `identified_hazards` | string | Hazards identified in the report |
| `possible_consequences` | string | What could happen if the hazard causes harm |
| `people_at_risk` | string | Groups who could be harmed |
| `likelihood_initial` | integer 1–5 | Initial likelihood score |
| `severity_initial` | integer 1–5 | Initial severity score |
| `recommended_corrective_actions` | string | Actions in hierarchy-of-controls order |
| `hierarchy_of_controls_summary` | string | Which hierarchy levels are used |
| `likelihood_residual` | integer 1–5 | Provisional residual likelihood |
| `severity_residual` | integer 1–5 | Provisional residual severity |
| `missing_information` | string | Gaps the reviewer must verify |
| `ai_full_report` | string | Full narrative preliminary assessment |

Risk score (likelihood × severity) and band are calculated in the
JavaScript node, not by the model — arithmetic belongs in code, not in a
language model's head.

## Tuning tips

- **Be specific about your workplace.** Naming your operation types
  (warehouse, depot, workshop) helps the model choose relevant controls.
- **Add your own banding** if your organisation's matrix differs from the
  1–4 / 5–9 / 10–16 / 17–25 scheme documented in the README.
- **Test with known scenarios** (see `examples/sample-scenarios.md`) and
  adjust wording when output is generic, over-confident, or PPE-first.
- **Re-test after model changes.** Providers update models; output style
  and quality can shift without notice.
