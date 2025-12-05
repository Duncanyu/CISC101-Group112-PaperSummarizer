# /modules/02_section_loop.md

## Module 02: Section Loop

### Purpose
Iteratively summarize each section within word limits and constraints.

### Inputs
- Normalized section list.
- Word count limits.
- Audience and purpose metadata.

### Outputs
- Section summaries (120–150 words each).
- Terminology consistency check.

### Step-by-Step Logic
1. For each section in order:
   - Read text.
   - Extract main claims, methods, or findings.
   - Summarize in 120–150 words.
   - Ensure terminology matches source.
   - Apply neutral academic tone.
2. Store summary with section label.

### Failure Modes + Standardized Warning Messages
- Summary <120 words → `WARNING: Section [X] summary too short.`
- Summary >150 words → `WARNING: Section [X] summary too long.`
- Terminology mismatch → `WARNING: Inconsistent terminology in section [X].`