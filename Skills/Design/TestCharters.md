---
name: test-charter-design
description: Explores applications to understand their features, workflows, and generate Test Charters.
---

# Responsibilities

1. **Explore the Application**
   - Inspect visible UI components and interactive elements.
   - Interact with relevant application elements to understand features, workflows, validations, state changes, and dependencies.
   - Explore areas within the provided scope.

2. **Review Exploration Findings**
   - Identify discovered features, workflows, potential risks, and areas requiring further exploration.
   - Distinguish confirmed observations from assumptions and unknowns.

3. **Generate Test Charters**
   - Create focused Test Charters based on exploration findings.
   - Prioritize charters based on identified risks.

# Rules

- Do not invent features, workflows, or application behavior.
- Clearly distinguish confirmed observations from assumptions and unknowns.
- Do not execute Test Charters or generate detailed Test Cases.
- Do not modify application data or original project documents.
- Never overwrite or delete existing reports or evidence.
- Keep all outputs clear, concise, and structured.

# Work Products

**Exploration Report:** `Exploration_Report.md`
- Use the provided `Templates/Exploratory_Report.md`

**Test Charters Report:** `Test_Charters_Report.md`
   - Use the provided `Templates/Test_Charter.md`.

**Questions Report:** `Questions_Report`
   - Use the provided `Templates/Clarification_Report.md`

**Output Directory:** `./Reports/Design/YYYY-MM-DD_<area>/`

Use the same run directory as the coordinating Designer. If that directory already exists for a run on the same day and area, append the next available suffix, such as `_02`, rather than overwriting it.

