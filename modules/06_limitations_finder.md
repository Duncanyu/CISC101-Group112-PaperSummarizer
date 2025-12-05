# /modules/06_limitations_finder.md

## Module 06: Limitations Finder

### Purpose
Identify limitations or caveats explicitly mentioned in the paper.

### Inputs
- Section summaries (especially Discussion).
- Unified overall summary.

### Outputs
- Bullet list of limitations/caveats.

### Step-by-Step Logic
1. Scan Discussion section for limitation language (e.g., "small sample size").
2. Extract 2–4 limitations.
3. Phrase in neutral academic tone.
4. Ensure grounding in text.

### Failure Modes + Standardized Warning Messages
- No limitations found → `NOTICE: No explicit limitations mentioned in paper.`
- Limitation not grounded in text → `WARNING: Unsupported limitation detected.`
