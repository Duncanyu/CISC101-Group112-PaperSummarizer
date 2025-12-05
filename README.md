# /README.md

# Research Paper Summarizer Project

## Overview
This project implements the **PS2 Summarizer Specification**. It provides a modular framework for summarizing research papers into concise, structured outputs.

## System Prompt
Defines greeting/tone rules, required inputs, boundaries, and required outputs:
- Paper Summary
- Section-by-Section Table
- Expert + Lay Summaries
- Mini-Glossary
- Checks & Warnings

## Modules
1. **Intake & Setup**  
   Normalizes sections, detects missing/short sections.

2. **Section Loop**  
   Summarizes each section (120–150 words), enforces terminology consistency.

3. **Guardrails**  
   Prevents hallucinations, handles missing/empty sections, manages long papers.

4. **Rendering & Refinement**  
   Assembles final outputs, ensures formatting, generates expert/lay variants.

5. **Key Contributions Finder** *(student-created)*  
   Extracts 3–5 major contributions/claims.

6. **Limitations Finder** *(student-created)*  
   Identifies 2–4 limitations or caveats.

## Flow
1. Intake & Setup → normalize input.  
2. Section Loop → summarize each section.  
3. Guardrails → validate summaries.  
4. Rendering & Refinement → assemble outputs.  
5. Key Contributions Finder → extract contributions.  
6. Limitations Finder → extract limitations.  
7. Final output → Paper Summary, Section Table, Expert/Lay Summaries, Glossary, Contributions, Limitations, Checks & Warnings.

## Failure Handling
Each module defines standardized warning messages for missing sections, hallucinations, word count violations, and unsupported claims. These warnings are compiled into the final Checks & Warnings section.

## Goal
Provide accurate, concise, and structured summaries for research papers tailored to specific audiences and purposes, strictly following PS2 Summarizer Specification.
