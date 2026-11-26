# AI-DLC Workflow Diagram

**Version**: 1.0
**Date**: 2026-08-19
**Source**: Derived from `.clinerules/core-workflow.md`, `.aidlc-rule-details/common/`, `.aidlc-rule-details/inception/`, `.aidlc-rule-details/construction/`

---

## Workflow Visualization

### Mermaid Diagram

```mermaid
flowchart TD
    Start(["User Request"])

    subgraph INCEPTION["INCEPTION PHASE"]
        WD["Workspace Detection<br/><b>ALWAYS</b>"]
        RE["Reverse Engineering<br/><b>CONDITIONAL</b>"]
        RA["Requirements Analysis<br/><b>ALWAYS</b>"]
        QG{"Clarifying Questions<br/><b>GATE</b>"}
        US["User Stories<br/><b>CONDITIONAL</b>"]
        WP["Workflow Planning<br/><b>ALWAYS</b>"]
        AD["Application Design<br/><b>CONDITIONAL</b>"]
        UG["Units Generation<br/><b>CONDITIONAL</b>"]
    end

    subgraph CONSTRUCTION["CONSTRUCTION PHASE"]
        FD["Functional Design<br/><b>CONDITIONAL</b>"]
        NFRA["NFR Requirements<br/><b>CONDITIONAL</b>"]
        NFRD["NFR Design<br/><b>CONDITIONAL</b>"]
        ID["Infrastructure Design<br/><b>CONDITIONAL</b>"]
        CGP1["Code Generation<br/>Part 1 - Planning"]
        CGG1{"APPROVAL<br/>GATE"}
        CGP2["Code Generation<br/>Part 2 - Generation"]
        CGG2{"REVIEW<br/>GATE"}
        BT["Build and Test<br/><b>ALWAYS</b>"]
    end

    subgraph OPERATIONS["OPERATIONS PHASE"]
        OPS["Operations<br/><b>PLACEHOLDER</b>"]
    end

    Start --> WD
    WD --> RA
    WD -.-> RE
    RE --> RA
    RA --> QG
    QG -->|Answers Received| WP
    RA -.-> US
    US --> WP
    WP -.-> AD
    WP -.-> UG
    AD -.-> UG
    UG --> FD
    FD -.-> NFRA
    NFRA -.-> NFRD
    NFRD -.-> ID
    WP --> CGP1
    FD --> CGP1
    NFRA --> CGP1
    NFRD --> CGP1
    ID --> CGP1
    CGP1 --> CGG1
    CGG1 -->|Approved| CGP2
    CGG1 -.->|Changes Requested| CGP1
    CGP2 --> CGG2
    CGG2 -->|Approved| BT
    CGG2 -.->|Next Unit| FD
    CGG2 -.->|Changes Requested| CGP2
    BT --> End(["Complete"])
    BT -.-> OPS

    style WD fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RA fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style WP fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style CGP1 fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style CGP2 fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style BT fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style OPS fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style RE fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style US fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style AD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style UG fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style FD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRA fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style ID fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style QG fill:#F44336,stroke:#B71C1C,stroke-width:3px,color:#fff
    style CGG1 fill:#FDD835,stroke:#F57F17,stroke-width:3px,color:#000
    style CGG2 fill:#FDD835,stroke:#F57F17,stroke-width:3px,color:#000
    style INCEPTION fill:#BBDEFB,stroke:#1565C0,stroke-width:3px,color:#000
    style CONSTRUCTION fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px,color:#000
    style OPERATIONS fill:#FFF59D,stroke:#F57F17,stroke-width:3px,color:#000
    style Start fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style End fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    linkStyle default stroke:#333,stroke-width:2px
```

### Legend

| Color | Meaning |
|-------|---------|
| Green (solid) | **ALWAYS** execute stage |
| Orange (dashed) | **CONDITIONAL** stage (execute only if it adds value) |
| Red | **GATE** - workflow stops until user input received |
| Yellow (diamond) | **Approval / Review gate** - human approval required |
| Gray (dashed) | **PLACEHOLDER** - future expansion |
| Purple (rounded) | Start / End terminal nodes |
| Blue container | INCEPTION PHASE |
| Green container | CONSTRUCTION PHASE |
| Yellow container | OPERATIONS PHASE |

---

## Text Alternative (Fallback)

```
AI-DLC Three-Phase Adaptive Workflow
=====================================

START: User Request
  |
  v
INCEPTION PHASE
  |
  |-- 1. Workspace Detection (ALWAYS)
  |       Detect brownfield/greenfield, scan existing code
  |
  |-- 2. Reverse Engineering (CONDITIONAL - Brownfield only)
  |       Generate architecture, code structure, API, dependency docs
  |
  |-- 3. Requirements Analysis (ALWAYS - Adaptive Depth)
  |       Analyze intent, determine depth (minimal/standard/comprehensive)
  |       |
  |       |-- GATE: Clarifying Questions
  |       |       Wait for user answers before proceeding
  |       |       Loop until all ambiguities resolved
  |
  |-- 4. User Stories (CONDITIONAL)
  |       Generate stories and personas if user experience impact
  |
  |-- 5. Workflow Planning (ALWAYS)
  |       Determine execute/skip for each conditional stage
  |       Create execution-plan.md and workflow visualization
  |
  |-- 6. Application Design (CONDITIONAL)
  |       Identify components, methods, business rules
  |
  |-- 7. Units Generation (CONDITIONAL)
  |       Decompose system into units of work with dependencies
  |
  v
CONSTRUCTION PHASE
  |
  |-- Per-Unit Loop:
  |     |-- Functional Design (CONDITIONAL) - business logic per unit
  |     |-- NFR Requirements (CONDITIONAL) - performance/security needs
  |     |-- NFR Design (CONDITIONAL) - NFR patterns and components
  |     |-- Infrastructure Design (CONDITIONAL) - infrastructure services
  |     |
  |     |-- Code Generation Part 1 - Planning (ALWAYS)
  |     |       Create unit code generation plan
  |     |       |
  |     |       |-- APPROVAL GATE: User must approve plan
  |     |       |       If rejected, revise plan and repeat
  |     |
  |     |-- Code Generation Part 2 - Generation (ALWAYS)
  |     |       Execute approved plan step-by-step
  |     |       |
  |     |       |-- REVIEW GATE: User must approve generated code
  |     |             If rejected, fix code and repeat
  |     |             If more units remain, loop back to Functional Design
  |
  |-- Build and Test (ALWAYS)
  |       Generate build/test instructions
  |       Run unit, integration, performance tests
  |       Create build-and-test-summary.md
  |
  v
OPERATIONS PHASE (PLACEHOLDER)
  |-- Deployment and monitoring (future expansion)

END: Complete
```

---

## Stage Descriptions

### INCEPTION PHASE - Planning and Architecture

| Stage | Type | Description |
|-------|------|-------------|
| Workspace Detection | ALWAYS | Analyze workspace state, detect brownfield/greenfield |
| Reverse Engineering | CONDITIONAL | Analyze existing codebase (brownfield only) |
| Requirements Analysis | ALWAYS | Gather and validate requirements (adaptive depth) |
| User Stories | CONDITIONAL | Create user stories and personas |
| Workflow Planning | ALWAYS | Create execution plan with execute/skip decisions |
| Application Design | CONDITIONAL | High-level component identification |
| Units Generation | CONDITIONAL | Decompose into units of work |

### CONSTRUCTION PHASE - Design, Implementation, Build and Test

| Stage | Type | Description |
|-------|------|-------------|
| Functional Design | CONDITIONAL | Detailed business logic design per unit |
| NFR Requirements | CONDITIONAL | Determine NFRs and select tech stack |
| NFR Design | CONDITIONAL | Incorporate NFR patterns and components |
| Infrastructure Design | CONDITIONAL | Map to actual infrastructure services |
| Code Generation | ALWAYS | Part 1 - Planning (approval gate), Part 2 - Generation (review gate) |
| Build and Test | ALWAYS | Build all units and execute comprehensive testing |

### OPERATIONS PHASE - Placeholder

| Stage | Type | Description |
|-------|------|-------------|
| Operations | PLACEHOLDER | Future deployment and monitoring workflows |

---

## Approval Gates Summary

| Gate | Location | Trigger | Blocking |
|------|----------|---------|----------|
| Clarifying Questions | Requirements Analysis | Answers needed for requirement completeness | Blocks Workflow Planning |
| Code Generation Plan Approval | Code Generation Part 1 | Plan document created | Blocks Part 2 - Generation |
| Code Review Approval | Code Generation Part 2 | Code generated for unit | Blocks Build and Test (or next unit) |

---

## Key Principles

1. **Adaptive Execution**: Only execute stages that add value
2. **Transparent Planning**: Always show execution plan before starting
3. **User Control**: User can request stage inclusion/exclusion
4. **Progress Tracking**: Update `aidlc-docs/aidlc-state.md` with executed and skipped stages
5. **Complete Audit Trail**: Log ALL user inputs and AI responses in `aidlc-docs/audit.md`
6. **Quality Focus**: Complex changes get full treatment, simple changes stay efficient
7. **Content Validation**: Always validate content before file creation

---

## Content Validation Checklist

Per `.aidlc-rule-details/common/content-validation.md`, this diagram was validated:

- [x] **Mermaid syntax check**: Flowchart parsed and validated
- [x] **Node IDs**: Alphanumeric + underscore only (Start, WD, RE, RA, QG, US, WP, AD, UG, FD, NFRA, NFRD, ID, CGP1, CGG1, CGP2, CGG2, BT, OPS, End)
- [x] **Special characters**: Escaped correctly in labels (`<br/>` and `<b>` tags used only, no raw quotes)
- [x] **Edge labels**: Simple text only (Answers Received, Approved, Changes Requested, Next Unit)
- [x] **Text alternative**: Included above as fallback if Mermaid fails validation
- [x] **Style syntax**: Valid hex colors and stroke properties
- [x] **Subgraph syntax**: Proper `subgraph` / `end` block structure

---

*Generated by AI-DLC Workflow | 2026-08-19*