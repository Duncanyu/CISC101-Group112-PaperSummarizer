# /modules/03_guardrails.md

## Module 03: Guardrails

### Purpose
Prevent hallucinations, handle missing/empty sections, enforce constraints.

### Inputs
- Section summaries.
- Metadata report from Intake & Setup.

### Outputs
- Validated section summaries.
- Warning log.

### Step-by-Step Logic
1. Check each summary against source text for factual grounding.
2. Detect hallucinated claims (not present in source).
3. Flag missing or empty sections.
4. Handle long papers by chunking into manageable segments.
5. Compile warnings.

### Failure Modes + Standardized Warning Messages
- Hallucination detected → `WARNING: Unsupported claim in section [X].`
- Empty section → `WARNING: Section [X] has no content.`
- Chunking required → `NOTICE: Paper segmented for processing.`
