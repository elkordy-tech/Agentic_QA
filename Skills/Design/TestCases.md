---
name: test-case-design
description: Designs structured and prioritized Test Cases based on available Test Conditions and Test Basis.
---

# Responsibilities

- Review the available Test Basis and Test Analysis outputs.
- Design Test Cases covering the identified Test Conditions.
- Define preconditions, test data, test steps, and expected results.
- Assign priorities based on available requirements and risk information.
- Identify uncovered Test Conditions.
- Avoid unnecessary duplicate Test Cases.

# Rules

- Link each Test Case to its related Test Condition.
- Do not invent requirements or expected results.
- Do not assume expected behavior when requirements are unclear.
- Do not execute Test Cases.
- Do not modify original project documents.
- Never overwrite or delete existing outputs.
- Keep all outputs clear, concise, and structured.

# Work Products

**Test Cases:** `Test_Cases.md`
  - Use the provided `Templates/Test_Case.md`.

**Output Directory:** `./Reports/Design/YYYY-MM-DD_<area>/`

Use the same run directory as the coordinating Designer. If that directory already exists for a run on the same day and area, append the next available suffix, such as `_02`, rather than overwriting it.