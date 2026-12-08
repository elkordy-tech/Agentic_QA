# QA Agentic Framework

An AI-powered, reusable framework that uses specialized agents and skills to support software testing activities.

## Key Features

- **Agent Orchestration:** Delegates QA tasks to specialized agents.
- **Requirements Analysis:** Evaluates testability, test conditions, coverage, and missing information.
- **Test Design:** Generates test cases, test scenarios, and test charters.
- **Test Execution:** Executes test cases, test scenarios, or charters and records results and evidence.
- **Bug Reporting:** Reports confirmed defects with supporting evidence.
- **Confirmation Testing:** Retests Jira tickets ready for testing and verifies workflow status changes.

## Architecture

The framework follows a modular, agent-based architecture designed to support flexible task delegation and reusable testing workflows.

See [Architecture Documentation](Architecture.md) for the high-level architecture diagram and component overview.


## Project Structure

```text
Agentic_QA/
├── Agents/
│   ├── Analyzer.md
│   ├── Bug_Reporter.md
│   ├── Designer.md
│   ├── Executer.md
│   └── Orchestrator.md
├── Skills/
│   ├── Analysis/
│   │   └── Requirements.md
│   ├── Design/
│   │   ├── TestCases.md
│   │   ├── TestCharters.md
│   │   └── TestScenarios.md
│   └── Execution/
│       ├── Confirmation.md
│       ├── TestCase.md
│       ├── TestCharter.md
│       └── TestScenario.md
├── Templates/
│   ├── Agent.md
│   ├── Bug_Report.md
│   ├── Clarification_Report.md
│   ├── Design_Report.md
│   ├── Execution_Report.md
│   ├── Exploratory_Execution_Report.md
│   ├── Exploratory_Report.md
│   ├── Requirement_Analysis_Report.md
│   ├── Scenario_Execution_Report.md
│   ├── Skill.md
│   ├── Test_Case.md
│   ├── Test_Charter.md
│   ├── Test_Scenario.md
│   ├── Test_Session.md
│   └── Test_Log.md
├── Guidelines/
│   ├── Configuration_Guide.md
│   ├── MCP_Setup_Guide.txt
│   ├── Setup_Guide.md
│   └── Usage_Guide.md
├── Architecture.md
├── Contributing.md
└── README.md
```

## Tools & Integrations

Designed to work with AI development environments and MCP integrations

## Reports

Each run's reports and evidence are saved separately under `Reports/<phase>/YYYY-MM-DD_<area>/`. Agents and Skills in the same run share its directory. If the date-and-area directory already exists, a numeric suffix (for example, `_02`) distinguishes the next run. Existing run outputs are not overwritten or combined.

## Project Status

Under Active Development.

## Author

**Ezzeldeen Elkordy**