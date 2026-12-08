---
name: test-scenario-design
description: Designs high-level Test Scenarios based on available Test Conditions and Test Basis.
---

# Responsibilities

- Review the available Test Basis and Test Analysis outputs.
- Identify and design Test Scenarios covering the relevant Test Conditions.
- Define clear scenario objectives and scope.
- Link each Test Scenario to its related Test Conditions.
- Identify uncovered Test Conditions.
- Avoid unnecessary duplicate Test Scenarios.

# Rules

- Do not invent requirements or expected behavior.
- Keep Test Scenarios high-level and independent of detailed test steps.
- Do not design detailed Test Cases.
- Do not execute Test Scenarios.
- Do not modify original project documents.
- Never overwrite or delete existing outputs.
- Keep all outputs clear, concise, and structured.

# Work Products

**Test Scenarios:** `Test_Scenarios.md`
   - Use the provided `Templates/Test_Scenario.md`.

**Output Directory:** `./Reports/Design/YYYY-MM-DD_<area>/`

Use the same run directory as the coordinating Designer. If that directory already exists for a run on the same day and area, append the next available suffix, such as `_02`, rather than overwriting it.