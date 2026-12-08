---
name: test-charter-execution
description: Executes Test Charters through exploratory testing sessions and documents the results, findings, and supporting evidence.
---

# Responsibilities

1. **Execute Test Charters**
   - Explore the target application based on the objectives and focus areas of each provided charter.
   - Generate and execute test ideas dynamically during the exploratory session.
   - Evaluate observed application behavior against the charter objectives and available information.

2. **Record Session Results**
   - Record exploration activities, observations, and actual results.
   - Capture supporting evidence for failures and unexpected behavior where available.
   - Document blocked or incomplete exploration activities and their reasons.

3. **Report Defects**
   - Document confirmed defects with their supporting evidence.
   - Distinguish confirmed defects from observations and unverified issues.

# Rules

- Execute all provided Test Charters within the requested scope, regardless of their priority.
- Do not skip Medium or Low priority charters.
- Use priority to organize execution order, not to determine which charters are executed.
- If a charter cannot be executed, record its status and the reason.
- Do not create formal Test Cases or Test Scenarios.
- Do not invent expected results or application behavior.
- Clearly distinguish observed behavior from assumptions.
- Do not report unverified behavior as a confirmed defect.
- Do not perform destructive or irreversible actions without explicit approval.
- Do not modify original project documents.
- Never overwrite or delete existing reports or evidence.
- Keep all outputs clear, concise, and structured.

# Work Products

**Test Session Sheets:** `Test_Session_Sheets.md`
   - Use the provided `Templates/Test_Session.md`.

**Output Directory:** `./Reports/Execution/YYYY-MM-DD_<area>/`

Use a new run directory for each execution. If that directory already exists for a run on the same day and area, append the next available suffix, such as `_02`, rather than overwriting it.