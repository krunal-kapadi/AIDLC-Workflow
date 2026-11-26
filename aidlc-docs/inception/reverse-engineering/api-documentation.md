# API Documentation

## REST APIs

None. The AI-DLC plugin is a folder-based Markdown workflow system with no REST endpoints, HTTP services, or network APIs.

## Internal APIs

The system exposes a set of document-driven "interfaces" — Markdown files and command conventions that the AI model (Cline) interprets. These are the internal contracts of the system.

### Interface: User Request / Mode Selection
- **File(s)**: .clinerules/core-workflow.md, .clinerules/AI-DLC-Workflow-React-v4.md
- **Methods**:
  - `ParseRequest(request)` → Mode + Modifiers
    - **Parameters**: Natural language user request containing mode keywords
    - **Return Types**: Primary Mode (Full/Lite/Sandbox/Discussion/Review/Debug/Dry-Run/Batch/Doc) + Modifiers (Private/Terse)
    - **Validation**: Precedence rules resolve conflicts (Dry-Run > Debug > Review > Discussion > Batch > Doc > Sandbox > Lite > Full)
  - `ResolvePrecedence(request)` → Final Mode
    - **Parameters**: Request text with multiple mode keywords
    - **Return Types**: Single resolved mode using deterministic priority order

### Interface: Session Continuity
- **File(s)**: .clinerules/core-workflow.md, .aidlc-rule-details/common/session-continuity.md
- **Methods**:
  - `DetectProject()` → Existing/New
    - **Return Types**: Boolean — checks if aidlc-docs/aidlc-state.md exists
  - `LoadState()` → ProjectStatus
    - **Return Types**: Project name, current phase, current stage, health status, last completed, next step
  - `PresentWelcomeBack(status)` → Prompt
    - **Parameters**: ProjectStatus object
    - **Return Types**: Welcome Back prompt with options A (Continue) / B (Review previous stage)

### Interface: Workspace Detection
- **File(s)**: .aidlc-rule-details/inception/workspace-detection.md
- **Methods**:
  - `ScanWorkspace()` → WorkspaceState
    - **Return Types**: Existing Code (Yes/No), Programming Languages, Build System, Project Structure, Workspace Root
  - `DetermineProjectType(workspaceState)` → brownfield/greenfield
    - **Parameters**: WorkspaceState object
    - **Return Types**: Boolean — brownfield = existing code found; greenfield = empty workspace

### Interface: Stage Execution
- **File(s)**: .aidlc-rule-details/inception/*.md, .aidlc-rule-details/construction/*.md
- **Methods**:
  - `ExecuteStage(stageName, context)` → Artifacts
    - **Parameters**: Stage name (Workspace Detection, Reverse Engineering, Requirements Analysis, User Stories, Workflow Planning, Application Design, Units Generation, Functional Design, NFR Requirements, NFR Design, Infrastructure Design, Code Generation, Build and Test), loaded context
    - **Return Types**: Stage-specific artifacts (markdown files in aidlc-docs/)
  - `PresentCompletionMessage(artifacts)` → ReviewPrompt
    - **Parameters**: Generated artifacts
    - **Return Types**: Completion message with REVIEW REQUIRED and WHAT'S NEXT sections
  - `WaitForApproval()` → UserResponse
    - **Return Types**: Explicit approval, change request, or skipped stage request
    - **Validation**: MANDATORY — no stage proceeds without explicit user approval

### Interface: Adaptive Depth
- **File(s)**: .aidlc-rule-details/common/depth-levels.md
- **Methods**:
  - `DetermineDepth(problem)` → DetailLevel
    - **Parameters**: Request clarity, problem complexity, scope, risk level, available context, user preferences
    - **Return Types**: Minimal/Standard/Comprehensive detail level for artifacts

### Interface: Question Handling
- **File(s)**: .aidlc-rule-details/common/question-format-guide.md, .clinerules/core-workflow.md
- **Methods**:
  - `CreateQuestionFile(phaseName, questions)` → QuestionFile
    - **Parameters**: Phase name, questions with multiple-choice options
    - **Return Types**: Markdown file with [Answer]: tags (e.g., `{phase-name}-questions.md`)
  - `AnalyzeAnswers(questionFile)` → Ambiguities/Contradictions
    - **Parameters**: Answered question file
    - **Return Types**: List of detected contradictions and ambiguities
  - `CreateClarificationFile(issues)` → ClarificationFile
    - **Parameters**: Detected contradictions/ambiguities
    - **Return Types**: `{phase-name}-clarification-questions.md` with targeted follow-up questions

### Interface: Audit Logging
- **File(s)**: aidlc-docs/audit.md, .clinerules/core-workflow.md
- **Methods**:
  - `LogRequest(request, mode)` → AuditEntry
    - **Parameters**: User's raw request, selected mode
    - **Return Types**: Audit entry with ISO 8601 timestamp
  - `LogOutcome(action, files, verification)` → AuditEntry
    - **Parameters**: Action performed, files changed, build/lint verification results
    - **Return Types**: Completion audit entry
  - **Validation**: Never delete or overwrite audit.md — always append

### Interface: State Tracking
- **File(s)**: aidlc-docs/aidlc-state.md, .clinerules/core-workflow.md
- **Methods**:
  - `UpdateProgress(stage)` → StateFile
    - **Parameters**: Completed stage
    - **Return Types**: Updated aidlc-state.md with progress checkboxes
  - `LogArchitectureDecision(decision, reason, alternatives, status)` → StateFile
    - **Parameters**: Architecture decision details
    - **Return Types**: Entry under ## Architecture Decisions

### Interface: Extension Opt-In
- **File(s)**: .aidlc-rule-details/extensions/reactjs11/moon60-40.opt-in.md, .aidlc-rule-details/inception/requirements-analysis.md
- **Methods**:
  - `ScanOptInPrompts()` → OptInQuestions
    - **Return Types**: List of opt-in questions from all loaded *.opt-in.md files
  - `LoadExtensionRules(extensionName)` → RuleFile
    - **Parameters**: Extension name (strip `.opt-in.md` → `.md`)
    - **Return Types**: Full rules file for opted-in extensions only

## Data Models

### Model: ProjectStatus
- **Fields**:
  - `projectName`: String — Project name
  - `description`: String — Project description
  - `repository`: String — Repository URL
  - `currentPhase`: Enum (INCEPTION/CONSTRUCTION/OPERATIONS)
  - `currentStage`: String — Current workflow stage
  - `build`: Enum (Passing/Failing/Not Verified)
  - `lint`: Enum (Passing/Failing/Not Verified)
  - `tests`: Enum (Passing/Failing/Not Verified)
  - `typescript`: Enum (Passing/Failing/Not Verified)
  - `gitStatus`: Enum (Clean/Uncommitted Changes)
  - `lastVerified`: ISODateString
- **Relationships**: Stored in aidlc-state.md; consumed by Session Continuity for Welcome Back prompt
- **Validation**: Strict schema with enumerated values; human-readable but structured

### Model: WorkspaceState
- **Fields**:
  - `existingCode`: Boolean — Whether source files found
  - `programmingLanguages`: String[] — Detected languages
  - `buildSystem`: Enum (Maven/Gradle/npm/Brazil/None)
  - `projectStructure`: Enum (Monolith/Microservices/Library/Empty)
  - `workspaceRoot`: String — Absolute path
- **Relationships**: Determines brownfield/greenfield flag; drives Reverse Engineering execution
- **Validation**: Source code extensions (.java, .py, .js, .ts, .jsx, .tsx, etc.) and build files check

### Model: AuditEntry
- **Fields**:
  - `title`: String — Feature/Bug/Refactor description
  - `timestamp`: ISODateString — ISO 8601
  - `mode`: Enum (Full/Lite/Doc/Batch)
  - `userInput`: String — Normalized one-line user request
  - `action`: String — What was done
  - `filesChanged`: String[] — List of modified files
  - `verification`: Object — npm run build/lint results
  - `definitionOfDone`: Enum (Met/Partial)
  - `status`: Enum (Complete/In Progress/Blocked)
- **Relationships**: Appended to aidlc-docs/audit.md; never overwritten
- **Validation**: Full mode uses detailed template; Lite/Doc/Batch use one-line format

### Model: Question
- **Fields**:
  - `number`: Integer — Question sequence
  - `text`: String — Clear, specific question
  - `options`: String[] — 2-5 meaningful multiple-choice options
  - `otherOption`: Boolean — MANDATORY "Other" as last option
  - `answer`: Enum (A/B/C/D/E/F) — User response via [Answer]: tag
- **Relationships**: Stored in phase question files; analyzed for contradictions/ambiguities
- **Validation**: Minimum 2 meaningful options + Other; options mutually exclusive; answer must be valid letter

### Model: ExecutionPlan
- **Fields**:
  - `detailedAnalysis`: Object — Transformation scope, change impact, component relationships, risk assessment
  - `workflowVisualization`: Mermaid — Phase flow with EXECUTE/SKIP status
  - `phasesToExecute`: Object[] — Stage name, status, rationale
  - `packageChangeSequence`: String[] — Brownfield update order
  - `estimatedTimeline`: String — Duration estimate
  - `successCriteria`: Object — Primary goal, key deliverables, quality gates
- **Relationships**: Stored in aidlc-docs/inception/plans/execution-plan.md; consumed by Workflow Planning presentation
- **Validation**: Must include all stages with EXECUTE/SKIP/COMPLETED status and rationale

### Model: UnitOfWork
- **Fields**:
  - `unitName`: String — Unit identifier
  - `responsibilities`: String[] — Unit responsibilities
  - `stories`: String[] — Mapped user stories
  - `dependencies`: String[] — Dependent units
  - `deploymentModel`: Enum (Service/Module) — Independent deployable or logical grouping
- **Relationships**: Stored in unit-of-work.md, unit-of-work-dependency.md, unit-of-work-story-map.md
- **Validation**: All stories assigned to units; unit boundaries validated against dependencies