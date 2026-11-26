# Code Structure

## Build System

- **Type**: None (folder-based plugin, no build step)
- **Configuration**: No package.json, no build config files, no dependencies. The plugin is a collection of Markdown files that are interpreted by Cline.

## Key Classes/Modules

```mermaid
flowchart TD
    WS[".clinerules/"]
    WS --> CW["core-workflow.md"]
    WS --> AW["AI-DLC-Workflow-React-v4.md"]
    WS --> RS["react-soc.md"]
    WS --> DS["daily-summary.md"]
    
    RD[".aidlc-rule-details/"]
    RD --> CM["common/ (6 files)"]
    RD --> INC["inception/ (7 files)"]
    RD --> CONS["construction/ (4 files)"]
    RD --> EXT["extensions/reactjs11/ (2 files)"]
    RD --> OPS["operations/ (1 file)"]
    
    DOCS["aidlc-docs/"]
    DOCS --> STATE["aidlc-state.md"]
    DOCS --> AUDIT["audit.md"]
    DOCS --> ROAD["ai-dlc-integration-roadmap.md"]
    DOCS --> DIAG["ai-dlc-workflow-diagram.md"]
    DOCS --> INC2["inception/ (5 dirs)"]
    DOCS --> CONS2["construction/ (2 dirs)"]
    DOCS --> OPS2["operations/"]
    
    ROOT["Root"]
    ROOT --> R1["README.md"]
    ROOT --> R2["PLUGIN-README.md"]
    ROOT --> R3["SETUP.md"]
```

### Existing Files Inventory

**Root level:**
- `README.md` - Project overview, installation options, usage guide, directory structure, license
- `PLUGIN-README.md` - Plugin-level overview, installation, usage, extension documentation
- `SETUP.md` - Detailed installation guide for the plugin

**.clinerules/ (Workflow Engine — 4 files):**
- `.clinerules/core-workflow.md` - Authoritative AI-DLC workflow v4 (mode selection, session continuity, state schema, error handling, change boundary, per-mode flow, Definition of Done, audit formats)
- `.clinerules/AI-DLC-Workflow-React-v4.md` - Duplicate/parallel v4 workflow specification (same content as core-workflow.md)
- `.clinerules/react-soc.md` - React Separation of Concerns rules (26 sections covering SRP, hooks, API access, state, Redux, React Query, utilities, types, forms, error handling, etc.)
- `.clinerules/daily-summary.md` - Daily progress report generator (triggered by /daily command)

**.aidlc-rule-details/common/ (Shared Rules — 6 files):**
- `.aidlc-rule-details/common/content-validation.md` - Content validation rules (ASCII diagram standards, Mermaid validation, error prevention)
- `.aidlc-rule-details/common/depth-levels.md` - Adaptive depth explanation (stage selection vs detail level)
- `.aidlc-rule-details/common/process-overview.md` - Technical reference of complete workflow structure with Mermaid diagram
- `.aidlc-rule-details/common/question-format-guide.md` - Question format rules (file-based questions, [Answer]: tags, contradiction detection)
- `.aidlc-rule-details/common/session-continuity.md` - Session continuity templates (Welcome Back prompt, artifact loading rules)
- `.aidlc-rule-details/common/welcome-message.md` - User-facing welcome message with ASCII diagram

**.aidlc-rule-details/inception/ (Planning Phase Rules — 7 files):**
- `.aidlc-rule-details/inception/workspace-detection.md` - Workspace scanning rules (greenfield vs brownfield determination)
- `.aidlc-rule-details/inception/reverse-engineering.md` - Reverse engineering process (13 steps, 10 artifact types)
- `.aidlc-rule-details/inception/requirements-analysis.md` - Requirements gathering (adaptive depth, intent analysis, clarifying questions)
- `.aidlc-rule-details/inception/user-stories.md` - User story generation (INVEST criteria, personas, acceptance criteria)
- `.aidlc-rule-details/inception/workflow-planning.md` - Execution plan creation (scope analysis, phase determination, risk assessment)
- `.aidlc-rule-details/inception/application-design.md` - High-level component design (components, methods, services)
- `.aidlc-rule-details/inception/units-generation.md` - Unit of work decomposition (planning + generation)

**.aidlc-rule-details/construction/ (Implementation Phase Rules — 4 files):**
- `.aidlc-rule-details/construction/functional-design.md` - Detailed business logic design per unit
- `.aidlc-rule-details/construction/nfr-requirements.md` - NFR determination and tech stack selection
- `.aidlc-rule-details/construction/code-generation.md` - Code generation rules (structure patterns, critical rules)
- `.aidlc-rule-details/construction/build-and-test.md` - Build and test execution rules

**.aidlc-rule-details/extensions/reactjs11/ (Optional Extensions — 2 files):**
- `.aidlc-rule-details/extensions/reactjs11/moon60-40.md` - Moon 60-40 model full rules (AI automates 60%, humans control 40%)
- `.aidlc-rule-details/extensions/reactjs11/moon60-40.opt-in.md` - Moon 60-40 opt-in prompt (declares extension and deferred rule loading)

**.aidlc-rule-details/operations/ (Deployment Placeholder — 1 file):**
- `.aidlc-rule-details/operations/operations.md` - Placeholder operations rules

**aidlc-docs/ (Project Documentation & State — 4 files + phase dirs):**
- `aidlc-docs/aidlc-state.md` - State tracking (template). Tracks phase, stage, progress, architecture, health, blockers
- `aidlc-docs/audit.md` - Audit trail (template). Logs all requests, actions, verification results
- `aidlc-docs/ai-dlc-integration-roadmap.md` - Integration roadmap
- `aidlc-docs/ai-dlc-workflow-diagram.md` - Workflow diagram documentation
- `aidlc-docs/inception/` (5 dirs: application-design/, plans/, requirements/, reverse-engineering/, user-stories/)
- `aidlc-docs/construction/` (2 dirs: build-and-test/, plans/)
- `aidlc-docs/operations/` (empty placeholder)

## Design Patterns

### Mode + Modifier Pattern
- **Location**: .clinerules/core-workflow.md, .clinerules/AI-DLC-Workflow-React-v4.md
- **Purpose**: Deterministically resolve user request keywords into execution modes and output modifiers
- **Implementation**: Keyword table maps trigger words (full, lite, sandbox, etc.) to modes; precedence rules resolve conflicts (Dry-Run > Debug > Review > Discussion > Batch > Doc > Sandbox > Lite > Full)

### Session Continuity Pattern
- **Location**: .clinerules/common/session-continuity.md, .clinerules/core-workflow.md
- **Purpose**: Allow resuming work across chat sessions
- **Implementation**: aidlc-state.md stores current phase/stage/progress; Welcome Back prompt loads state and presents options

### Approval Gate Pattern
- **Location**: All stage rule files (.aidlc-rule-details/inception/*.md, construction/*.md)
- **Purpose**: Human review checkpoint before proceeding to next stage
- **Implementation**: Each stage ends with "Present Completion Message" + "Wait for Explicit Approval" steps; user approval logged in audit.md

### File-Based Question Pattern
- **Location**: .aidlc-rule-details/common/question-format-guide.md
- **Purpose**: Ask clarifying questions without cluttering chat
- **Implementation**: Questions placed in dedicated .md files with [Answer]: tags; users fill in letter choices; contradictions detected and clarified

### Adaptive Depth Pattern
- **Location**: .aidlc-rule-details/common/depth-levels.md
- **Purpose**: Adjust detail level to problem complexity
- **Implementation**: Stage selection is binary (EXECUTE/SKIP); detail level within executed stages adapts based on request clarity, complexity, scope, risk, context, and user preference

### Documentation-Driven Architecture Pattern
- **Location**: Entire plugin
- **Purpose**: Define system behavior through Markdown rules interpreted by an AI model
- **Implementation**: No executable code — rules in .clinerules/ and .aidlc-rule-details/ define behavior; aidlc-docs/ tracks state; AI model (Cline) interprets both

## Critical Dependencies

### AI Execution Model
- **Name**: DeepSeek V4 Flash (via Cline)
- **Version**: Free tier (no Pro fallback)
- **Usage**: Primary execution model for interpreting and following AI-DLC rules
- **Purpose**: Provides fast/cheap scoped edit→verify loops; workflow de-risks complex tasks by decomposing them

### Development Environment
- **Name**: Cline (VS Code extension)
- **Version**: Current
- **Usage**: Loads .clinerules/ and executes the workflow
- **Purpose**: Provides the AI agent runtime that interprets AI-DLC rules

### Target Framework
- **Name**: React + TypeScript
- **Version**: React 19 (TypeScript latest)
- **Usage**: Target application framework (project-agnostic — plugin works with any React or similar project)
- **Purpose**: The framework the plugin guides development for

### Optional State Management (project-agnostic)
- **Name**: Redux Toolkit / Zustand
- **Version**: Project-specific
- **Usage**: State management patterns referenced by rules
- **Purpose**: Project-agnostic state management guidance