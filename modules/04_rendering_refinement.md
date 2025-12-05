# /modules/04_rendering_refinement.md

## Module 04: Rendering & Refinement

### Purpose
Assemble final outputs, ensure formatting consistency, and generate expert/lay variants.

### Inputs
- Validated section summaries.
- Warning log.
- Audience metadata.

### Outputs
- Unified overall summary (400–500 words).
- Section-by-section table.
- Expert Summary.
- Lay Summary.
- Mini-Glossary.
- Checks & Warnings.

### Step-by-Step Logic
1. Integrate section summaries into unified narrative (400–500 words).
2. Format section-by-section table.
3. Generate Expert Summary (technical).
4. Generate Lay Summary (simplified).
5. Extract 5–10 key terms for Mini-Glossary.
6. Append Checks & Warnings.

### Failure Modes + Standardized Warning Messages
- Overall summary <400 words → `WARNING: Overall summary too short.`
- Overall summary >500 words → `WARNING: Overall summary too long.`
- Formatting inconsistency → `WARNING: Output formatting error detected.`
