
# QA Agentic Framework – Architecture

## Overview

The QA Agentic Framework receives QA requests from users, delegates tasks to specialized Agents, and uses reusable Skills and available tools to perform the requested activities.

## High-Level Architecture

```mermaid
flowchart TB
    U(["USER<br/>Requests a QA task"])
    O["QA ORCHESTRATOR<br/>Plans and delegates the task"]

    subgraph CONTROL["CONTROL PLANE"]
        direction TB
        REG["AGENT AND SKILL REGISTRY<br/>Capabilities and requirements"]
        STATE["WORKFLOW STATE<br/>Tasks, dependencies, decisions and blockers"]
        POLICY["APPROVAL AND POLICY GATE<br/>Review checkpoints and restrictions"]
    end

    subgraph EXECUTION["EXECUTION PLANE"]
        direction LR
        AN["TEST ANALYZER"]
        DE["TEST DESIGNER"]
        EX["TEST EXECUTOR"]
        BR["BUG REPORTER"]
        SK["REUSABLE SKILLS<br/>Analysis and execution workflows"]
        TOOLS["TOOLS AND INTEGRATIONS<br/>Playwright · Mobile MCP · Jira · Other tools"]
    end

    subgraph ARTIFACTS["ARTIFACT PLANE"]
        direction LR
        REPORTS["REPORTS<br/>Analysis, design and execution outputs"]
        EVIDENCE["EVIDENCE<br/>Logs, screenshots and supporting files"]
        DEFECTS["DEFECT RECORDS<br/>Confirmed and published defects"]
    end

    APP[("TARGET APPLICATION / SYSTEM")]

    U --> O
    O <--> REG
    O <--> STATE
    O --> POLICY
    POLICY --> EXECUTION

    AN --> SK
    DE --> SK
    EX --> SK
    BR --> TOOLS
    SK --> TOOLS
    TOOLS <--> APP
    TOOLS --> REPORTS
    TOOLS --> EVIDENCE
    REPORTS --> DEFECTS
    EVIDENCE --> DEFECTS
    DEFECTS --> O
    REPORTS --> O
    EVIDENCE --> O
    O --> U
```

## Main Components

| Component | Responsibility |
|---|---|
| User | Defines the requested QA task. |
| QA Orchestrator | Understands requests, plans approved work, delegates tasks and summarizes verified results. |
| Agent and Skill Registry | Describes available capabilities, accepted inputs, produced artifacts and required tools. |
| Workflow State | Tracks task status, dependencies, decisions, approvals, outputs and blockers. |
| Approval and Policy Gate | Enforces user checkpoints, tool restrictions and destructive-action approvals. |
| Specialized Agents | Own delegated QA responsibilities and coordinate relevant Skills. |
| Reusable Skills | Provide specialized, reusable analysis and execution workflows. |
| Tools and Integrations | Enable interaction with applications, evidence sources and external systems. |
| Reports and Evidence | Preserve test products and supporting execution evidence. |
| Defect Records | Represent confirmed defects and their publication state. |

## Agent Responsibilities

| Agent | Responsibilities |
|---|---|
| Orchestrator | Entry point for requests, capability discovery, task planning, delegation and final verification. |
| Analyzer | Coordinates requirements and exploratory analysis Skills. |
| Designer | Converts analysis outputs into test designs, test cases and requirement clarification products. |
| Executor | Selects execution Skills and verifies test-case or exploratory execution results. |
| Bug Reporter | Checks duplicates and publishes prepared, confirmed defect records to the available tracking tool. |

## Input and Output Flow

1. The user provides an objective, scope, available inputs and optional approval checkpoints.
2. The Orchestrator resolves the requested capabilities through the Agent and Skill Registry.
3. The Orchestrator records the task plan and dependencies in Workflow State.
4. The Approval and Policy Gate permits work that is within the request and configured restrictions.
5. Agents delegate supported work to Skills and tools.
6. Skills produce reports and evidence in the framework report locations.
7. The Executor or relevant Agent verifies outputs and distinguishes completed work, observations, defects and blockers.
8. The Orchestrator returns a verified summary and does not claim success without confirmation.

## Artifact Contracts

Agents and Skills must use explicit, traceable artifacts.

| Artifact | Purpose |
|---|---|
| Requirements Analysis | Captures requirements, testability, test conditions and coverage criteria. |
| Exploratory Analysis | Captures observed application behavior and proposed test charters. |
| Test Design | Captures test design decisions, prioritized test cases and supporting requirements. |
| Execution Report | Captures actual results, execution status, evidence and blockers. |
| Exploratory Session Report | Captures charter execution, observations, findings and session evidence. |
| Defect Record | Captures one confirmed defect and links it to its test basis and evidence. |
| Clarification Report | Captures missing, ambiguous or conflicting information requiring a decision. |
| Workflow Summary | Captures selected Agents and Skills, actions, outputs and remaining blockers. |

Artifact contracts should define the accepted input names, produced filenames or directories, required fields, traceability identifiers and approval or publication status.

## Core Design Principles

- **Dynamic Discovery:** Agents and Skills are discovered when needed.
- **Explicit Contracts:** Agent, Skill and report boundaries are declared and verifiable.
- **Traceability:** Requirements, test conditions, tests, execution results, evidence and defects remain linked.
- **Workflow Independence:** Independent QA activities do not require an unrelated previous lifecycle stage.
- **Approval Awareness:** Destructive actions, external publishing and status changes require configured approval.
- **Evidence Preservation:** Original reports, application data and evidence are never silently overwritten or deleted.
- **Task Flexibility:** Users can request independent QA activities without following a mandatory sequence.
- **Reusability:** Skills can be reused across different projects.
- **Platform Independence:** Core Agent and Skill definitions remain independent of the AI environment.
