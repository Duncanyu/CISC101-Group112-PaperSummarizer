# /modules/03_guardrails.md

## Change Log
2025-12-05 Added evidence_mode strict option and standardized warnings for missing, empty and too short sections

## Module 03: Guardrails

### Purpose
Prevent hallucinations, handle missing or empty sections, enforce grounding and apply standardized warnings. Support strict evidence behavior using evidence_mode.

### Inputs
- Paper sections text keyed by section label.
- Section outputs produced by Module 02.
- Metadata report from Module 01.
- evidence_mode with allowed values strict or standard.

### Outputs
- Validated section outputs.
- Warning log with standardized messages.

### Step-by-Step Logic
1. Set evidence_mode.
   - If evidence_mode is missing, set evidence_mode to standard.
2. Standardized section availability checks for each section label in the normalized section list:
   1. If the section label does not exist in the provided paper sections text, emit missing section warning.
   2. If the section text exists but is empty after trimming, emit empty section warning.
   3. If the section text has fewer than 50 words, emit too short section warning.
3. Grounding and hallucination checks for each produced section output:
   1. Compare each claim, method description, result and conclusion in the section output to the corresponding section text.
   2. If evidence_mode is strict:
      - Remove or rewrite any statement that is not directly supported by the section text.
      - If the section text does not contain enough information to support a meaningful summary, emit the strict evidence insufficiency warning for that section.
   3. If evidence_mode is standard:
      - Allow paraphrase, but do not allow new facts not present in the section text.
   4. If unsupported content remains, emit the unsupported claim warning.
4. Long paper handling
   1. If a section text is too long to process in one pass, segment it into chunks.
   2. Validate that any claims in the output are supported by at least one chunk.
   3. Emit a notice that chunking was used.
5. Compile all warnings into the warning log and pass validated outputs forward.

### Failure Modes + Standardized Warning Messages
- Missing section → `WARNING: Section [X] missing from input.`
- Empty section → `WARNING: Section [X] has no content.`
- Section too short → `WARNING: Section [X] too short (<50 words). Summary may be incomplete.`
- Unsupported claim → `WARNING: Unsupported claim in section [X].`
- Strict evidence insufficient information → `WARNING: Not enough information in section [X] to summarize in strict evidence mode.`
- Chunking required → `NOTICE: Section [X] segmented for processing.`
- Invalid evidence_mode → `WARNING: Invalid evidence_mode. Using standard mode.`
