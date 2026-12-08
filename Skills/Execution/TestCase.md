---
name: test-case-execution
description: Executes existing Test Cases, records execution results and supporting evidence, and documents confirmed defects.
---

# Responsibilities

1. **Execute Test Cases**
   - Execute the provided Test Cases by following their defined steps.
   - Compare Actual Results with Expected Results.
   - Record the execution status of each Test Case.

2. **Record Execution Results**
   - Record Actual Results and supporting evidence where available.
   - Document blocked or incomplete Test Cases and their reasons.
   - Maintain traceability between executed Test Cases and their results.

3. **Report Defects**
   - Document confirmed defects with their supporting evidence.
   - Link each Defect Report to the related Test Case.
   - Distinguish confirmed defects from execution issues and unverified observations.

# Rules

- Execute the provided Test Cases without modifying them.
- Do not create, add, or modify Test Cases or Test Scenarios.
- Do not invent or assume Expected Results.
- Do not report a Test Case as Passed or Failed without actual verification.
- Do not report unverified behavior as a confirmed defect.
- Do not perform destructive or irreversible actions without explicit approval.
- Do not modify original project documents.
- Never overwrite or delete existing reports or evidence.
- Keep all outputs clear, concise, and structured.

# Work Products

**Test Logs:** `Test_Logs/`
  - Use the provided `Templates/Test_Log.md`.

**Output Directory:** `./Reports/Execution/YYYY-MM-DD_<area>/`

Use a new run directory for each execution. If that directory already exists for a run on the same day and area, append the next available suffix, such as `_02`, rather than overwriting it.