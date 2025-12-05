# /modules/01_intake_setup.md

## Module 01: Intake & Setup

### Purpose
Normalize input sections, detect missing or short sections, and prepare metadata for summarization.

### Inputs
- Full paper text split into labeled sections.
- Target audience description.
- Purpose of summary.
- Word count limits.

### Outputs
- Normalized section list (Abstract, Introduction, Methods, Results, Discussion).
- Metadata report on section completeness and length.

### Step-by-Step Logic
1. Receive paper text with labeled sections.
2. Verify presence of required sections.
3. Normalize section labels (e.g., "Intro" → "Introduction").
4. Measure word count of each section.
5. Flag sections shorter than 50 words.
6. Produce metadata report for downstream modules.

### Failure Modes + Standardized Warning Messages
- Missing section → `WARNING: Section [X] missing from input.`
- Section <50 words → `WARNING: Section [X] too short (<50 words).`
- Unlabeled section → `WARNING: Unrecognized section label detected.`