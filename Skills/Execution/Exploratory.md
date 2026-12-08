---
name: exploratory-execution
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

- Execute the provided Test Charters without modifying them.
- Do not create formal Test Cases or Test Scenarios.
- Do not invent expected results or application behavior.
- Clearly distinguish observed behavior from assumptions.
- Do not report unverified behavior as a confirmed defect.
- Do not perform destructive or irreversible actions without explicit approval.
- Do not modify original project documents.
- Never overwrite or delete existing reports or evidence.
- Keep all outputs clear, concise, and structured.

# Work Products

1. **Exploratory Execution Report:** `Exploratory_Execution_Report.md`
   - Use the provided `Templates/Exploratory_Execution_Report.md`.

2. **Test Session Sheets:** `Test_Session_Sheets.md`
   - Use the provided `Templates/Test_Session_Sheet.md`.

3. **Defect Reports:** `Defect_Reports/`
   - Use the provided `Templates/Bug_Report.md` for each confirmed defect.

**Output Directory:** `./Reports/Exploratory_Execution/`