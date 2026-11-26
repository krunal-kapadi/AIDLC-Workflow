# System Architecture

## System Overview

AI-DLC is a folder-based workflow plugin that operates as a set of Markdown rule files and documentation directories. It has no executable code, build step, or runtime dependencies. The system works by providing structured instructions to an AI model (Cline + DeepSeek V4 Flash) that executes the workflow against a target React + TypeScript project. The architecture is documentation-driven: rules define behavior, docs track state, and the AI model interprets both to drive development.

## Architecture Diagram

```mermaid
flowchart TD
    subgraph PLUGIN["AI-DLC Plugin"]
        CR[".clinerules/ (Workflow Engine)"]
        RD[".aidlc-rule-details/ (Stage Instructions)"]
        DOCS["aidlc-docs/ (State & Audit)"]
        ROOT["Root Docs (README, SETUP)"]
    end
    
    subgraph EXECUTION["Execution Environment"]
        CL["Cline + DeepSeek V4 Flash"]
    end
    
    subgraph TARGET["Target Project"]
        APP["React + TypeScript App"]
    end
    
    CR -->|"Loads rules"| CL
    RD -->|"Loads stage instructions"| CL
    DOCS -->|"Loads state & artifacts"| CL
    CL -->|"Executes workflow"| APP
    CL -->|"Writes artifacts"| DOCS
    CL -->|"Logs audit"| DOCS
    
    style PLUGIN fill:#BBDEFB,stroke:#1565C0,stroke-width:2px,color:#000
    style EXECUTION fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px,color:#000
    style TARGET fill:#FFF59D,stroke:#F57F17,stroke-width:2px,color:#000
```

## Component Descriptions

### .clinerules/ (Workflow Engine)
- **Purpose**: Defines the authoritative AI-DLC workflow rules that Cline follows
- **Responsibilities**:
  - Mode selection (Full, Lite, Sandbox, Discussion, Review, Debug, Dry-Run, Batch, Doc)
  - Modifier handling (Private, Terse)
  - Session continuity and welcome-back prompts
  - Audit log formats and Definition of Done
  - React Separation of Concerns (SoC) rules
  - Daily progress report generation
- **Dependencies**: None (standalone rule files)
- **Type**: Application (rule/instruction layer)

### .aidlc-rule-details/ (Stage Instructions)
- **Purpose**: Provides stage-by-stage detailed instructions for each workflow phase
- **Responsibilities**:
  - common/: Shared rules (content validation, depth levels, process overview, question format, session continuity, welcome message)
  - inception/: Planning phase rules (workspace detection, reverse engineering, requirements analysis, user stories, workflow planning, application design, units generation)
  - construction/: Implementation rules (functional design, NFR requirements, code generation, build and test)
  - extensions/: Optional extensions (reactjs11 — Moon 60-40 model)
  - operations/: Deployment placeholder rules
- **Dependencies**: Referenced by .clinerules/ workflow engine
- **Type**: Application (rule/configuration layer)

### aidlc-docs/ (Project Documentation & State)
- **Purpose**: Stores project state, audit trail, and phase-specific documentation
- **Responsibilities**:
  - aidlc-state.md: Tracks current phase, stage, progress, architecture, health, and blockers
  - audit.md: Complete audit trail of all requests and decisions
  - ai-dlc-integration-roadmap.md: Integration roadmap
  - ai-dlc-workflow-diagram.md: Workflow visualization
  - inception/, construction/, operations/: Phase-specific artifact directories
- **Dependencies**: Written to by the AI model during workflow execution
- **Type**: Application (state/documentation layer)

### Root Documentation (README.md, PLUGIN-README.md, SETUP.md)
- **Purpose**: Human-readable documentation for installation and usage
- **Responsibilities**:
  - README.md: Project overview, installation options, usage guide, directory structure
  - PLUGIN-README.md: Plugin-level overview and installation
  - SETUP.md: Detailed installation guide
- **Dependencies**: None
- **Type**: Application (documentation layer)

## Data Flow

```mermaid
sequenceDiagram
    participant User as Developer
    participant Cline as Cline + DeepSeek V4 Flash
    participant Rules as .clinerules/ + .aidlc-rule-details/
    participant Docs as aidlc-docs/
    participant App as Target React App

    User->>Cline: Request with mode keyword (e.g., "full", "lite")
    Cline->>Rules: Load workflow rules and stage instructions
    Cline->>Docs: Read aidlc-state.md (session continuity)
    Cline->>Docs: Log request in audit.md
    Cline->>App: Execute workflow stages (detect, analyze, design, code, test)
    Cline->>Docs: Write artifacts (requirements, design, code structure)
    Cline->>Docs: Update aidlc-state.md with progress
    Cline->>Docs: Log outcome in audit.md
    Cline-->>User: Present completion message with approval gate
```

## Integration Points

- **External APIs**: None (no external API calls)
- **Databases**: None (no database)
- **Third-party Services**: None (works with Cline + DeepSeek V4 Flash as the AI execution model)

## Infrastructure Components

- **CDK Stacks**: None
- **Deployment Model**: Folder-based plugin — copy 3 directories (.clinerules/, .aidlc-rule-details/, aidlc-docs/) into any project
- **Networking**: None