# Business Overview

## Business Context Diagram

```mermaid
flowchart TD
    User(["Developer / Team"])
    Plugin["AI-DLC Plugin"]
    Cline["Cline + DeepSeek V4 Flash"]
    Project["React + TypeScript Project"]
    
    User -->|"Uses AI-DLC workflow"| Plugin
    Plugin -->|"Provides rules & docs"| Cline
    Cline -->|"Executes workflow"| Project
    Project -->|"Produces code & artifacts"| User
    
    style User fill:#CE93D8,stroke:#6A1B9A,stroke-width:2px,color:#000
    style Plugin fill:#BBDEFB,stroke:#1565C0,stroke-width:2px,color:#000
    style Cline fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px,color:#000
    style Project fill:#FFF59D,stroke:#F57F17,stroke-width:2px,color:#000
```

## Business Description

- **Business Description**: AI-DLC (AI-Driven Development Life Cycle) is a portable, folder-based workflow plugin that provides a structured yet adaptive software development process for React + TypeScript projects. It guides AI models (Cline + DeepSeek V4 Flash) through a three-phase lifecycle (INCEPTION → CONSTRUCTION → OPERATIONS) with approval gates, audit trails, and session continuity. The plugin is project-agnostic and can be dropped into any React (or similar) project by copying three directories.

- **Business Transactions**:
  - **Workflow Mode Selection**: Parse user request to determine execution mode (Full, Lite, Sandbox, Discussion, Review, Debug, Dry-Run, Batch, Doc) and modifiers (Private, Terse)
  - **Session Continuity**: Detect existing project state and present Welcome Back prompt with current status
  - **Workspace Detection**: Scan workspace to determine greenfield vs brownfield project
  - **Reverse Engineering**: Analyze existing codebase and generate design artifacts (architecture, code structure, API docs, etc.)
  - **Requirements Analysis**: Gather and validate requirements with adaptive depth
  - **User Stories**: Convert requirements into user-centered stories with acceptance criteria
  - **Workflow Planning**: Determine which phases to execute and create execution plan
  - **Application Design**: Identify components, methods, and service layer design
  - **Units Generation**: Decompose system into manageable units of work
  - **Code Generation**: Generate code per unit with planning and generation parts
  - **Build and Test**: Build all units and execute comprehensive testing
  - **Audit Logging**: Record all requests, decisions, and outcomes in audit.md

- **Business Dictionary**:
  - **AI-DLC**: AI-Driven Development Life Cycle — the workflow system
  - **INCEPTION Phase**: Planning and architecture phase (Workspace Detection, Reverse Engineering, Requirements, Stories, Workflow Planning, Application Design, Units Generation)
  - **CONSTRUCTION Phase**: Design, implementation, build and test phase (Functional Design, NFR, Code Generation, Build & Test)
  - **OPERATIONS Phase**: Placeholder for future deployment and monitoring workflows
  - **Brownfield**: Existing project with code in the workspace
  - **Greenfield**: New project with no existing code
  - **Unit of Work**: Logical grouping of stories for development purposes
  - **Approval Gate**: Human review checkpoint before proceeding to next stage
  - **Audit Trail**: Complete log of all requests and decisions in audit.md
  - **Session Continuity**: Ability to resume work across chat sessions

## Component Level Business Descriptions

### .clinerules/ (Workflow Engine)
- **Purpose**: Provides the authoritative AI-DLC workflow rules that Cline loads and follows for every task
- **Responsibilities**:
  - Define mode selection and modifiers (Full, Lite, Sandbox, etc.)
  - Define session continuity and welcome-back prompts
  - Define audit log formats and Definition of Done
  - Enforce React Separation of Concerns (SoC) rules
  - Provide daily progress report generation

### .aidlc-rule-details/ (Stage Instructions)
- **Purpose**: Provides stage-by-stage detailed instructions for each workflow phase
- **Responsibilities**:
  - common/: Shared rules (content validation, depth levels, process overview, question format, session continuity, welcome message)
  - inception/: Planning phase rules (workspace detection, reverse engineering, requirements analysis, user stories, workflow planning, application design, units generation)
  - construction/: Implementation rules (functional design, NFR requirements, code generation, build and test)
  - extensions/: Optional extensions (reactjs11 — Moon 60-40 model)
  - operations/: Deployment placeholder rules

### aidlc-docs/ (Project Documentation & State)
- **Purpose**: Stores project state, audit trail, and phase-specific documentation
- **Responsibilities**:
  - aidlc-state.md: Tracks current phase, stage, progress, architecture, health, and blockers
  - audit.md: Complete audit trail of all requests and decisions
  - ai-dlc-integration-roadmap.md: Integration roadmap
  - ai-dlc-workflow-diagram.md: Workflow visualization
  - inception/, construction/, operations/: Phase-specific artifact directories

### Root Documentation (README.md, PLUGIN-README.md, SETUP.md)
- **Purpose**: Human-readable documentation for installation and usage
- **Responsibilities**:
  - README.md: Project overview, installation options, usage guide, directory structure
  - PLUGIN-README.md: Plugin-level overview and installation
  - SETUP.md: Detailed installation guide