---
name: test-scenario-execution
description: Executes Test Scenarios and records execution results and supporting evidence.
---

# Responsibilities

- Review the provided Test Scenarios and required inputs.
- Execute each Test Scenario using the available application and tools.
- Compare actual behavior with the scenario's documented expected outcome and record both.
- Assign an execution status: Pass / Fail / Blocked.
- Mark a scenario Blocked when its expected outcome is missing or unclear; explain what clarification is needed.
- Capture and organize supporting evidence.
- Report scenarios that could not be executed and explain why.

# Rules

- Do not invent expected results or requirements.
- Do not modify original project documents.
- Do not perform destructive actions without explicit approval.
- Do not report unverified behavior as a confirmed defect.
- Never overwrite or delete existing reports or evidence.
- Keep all execution results clear and structured.

# Work Products

**Test Scenario Execution Report:** `Scenario_Execution_Report.md`
   - Use the provided `Templates/Scenario_Execution_Report.md`.

**Output Directory:** `./Reports/Execution/YYYY-MM-DD_<area>/`

Use a new run directory for each execution. If that directory already exists for a run on the same day and area, append the next available suffix, such as `_02`, rather than overwriting it.