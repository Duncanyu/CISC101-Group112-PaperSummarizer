# /modules/02_section_loop.md

## Change Log
2025-12-05 Added summary_level input and conditional output formats for short and detailed modes

## Module 02: Section Loop

### Purpose
Iteratively summarize each section in source order while enforcing constraints, terminology consistency and required formatting based on summary_level.

### Inputs
- Normalized section list.
- Paper sections text keyed by section label.
- Word count limits.
- Audience and purpose metadata.
- summary_level with allowed values short or detailed.

### Outputs
- Section summaries stored with their original section labels.
- A terminology consistency report for all sections.
- A warning log for per section issues.

### Step-by-Step Logic
1. Set summary_level.
   - If summary_level is missing, set summary_level to detailed.
2. For each section in normalized section list order:
   1. Load the section text for that section label.
   2. If section text is missing or empty, do not summarize.
      - Emit the standardized warning described in Module 03 and continue to the next section.
   3. Extract the main claims, methods, results or conclusions present in the section text.
   4. Produce the section output based on summary_level:
      1. If summary_level is short:
         - Write a 1 to 2 sentence summary that covers the core point of the section.
      2. If summary_level is detailed:
         - Write one short paragraph summary within the per section word limit.
         - Then add a bullet list with 3 to 5 key points grounded in the section text.
   5. Ensure terminology matches the source text and remains consistent with prior sections.
   6. Apply a neutral academic tone and do not include direct quotes longer than one sentence.
   7. Store the section output using the original section label.
3. After all sections are processed, produce a terminology consistency report across section outputs.

### Failure Modes + Standardized Warning Messages
- Summary too short in detailed mode → `WARNING: Section [X] summary too short.`
- Summary too long in detailed mode → `WARNING: Section [X] summary too long.`
- Terminology mismatch → `WARNING: Inconsistent terminology in section [X].`
- Invalid summary_level → `WARNING: Invalid summary_level. Using detailed mode.`
