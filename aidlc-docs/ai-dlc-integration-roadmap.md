# AI-DLC Integration Roadmap

**Version**: 1.0
**Date**: 2026-08-19
**Project**: [Project Name] (React + TypeScript + Vite)
**Status**: ACTIVE

---

## 1. What is AI-DLC?

AI-DLC (AI-Driven Development Life Cycle) is an adaptive software development workflow that turns AI agents into verifiable, self-correcting engineering workflows. It follows a **Three-Phase Adaptive Workflow**:

| Phase | Purpose | Focus |
|-------|---------|-------|
| 🔵 INCEPTION | Planning & Architecture | WHAT to build and WHY |
| 🟢 CONSTRUCTION | Design, Implementation & Test | HOW to build it |
| 🟡 OPERATIONS | Deployment & Monitoring (Future) | How to DEPLOY and RUN it |

---

## 2. Current State in Your Project

### ✅ Already Installed
| Component | Location | Status |
|-----------|----------|--------|
| Core workflow rules | .clinerules/core-workflow.md | ✅ Active |
| Rule details | .aidlc-rule-details/ | ✅ Active |
| Extension (Moon 60-40) | .aidlc-rule-details/extensions/reactjs11/ | ✅ Available |
| AI-DLC docs | aidlc-docs/ | ✅ Created |

### ❌ Not Yet Done
| Component | Status |
|-----------|--------|
| Reverse Engineering artifacts | ❌ Not generated |
| Requirements documentation | ❌ Not generated |
| Workflow planning artifacts | ❌ Not generated |
| Unit of work decomposition | ❌ Not generated |

---

## 3. Complete AI-DLC Flow Structure

### 3.1 The Three-Phase Lifecycle

```mermaid
flowchart TD
    Start(["User Request"])
    
    subgraph INCEPTION["🔵 INCEPTION PHASE"]
        WD["Workspace Detection<br/><b>ALWAYS</b>"]
        RE["Reverse Engineering<br/><b>CONDITIONAL</b>"]
        RA["Requirements Analysis<br/><b>ALWAYS</b>"]
        Stories["User Stories<br/><b>CONDITIONAL</b>"]
        WP["Workflow Planning<br/><b>ALWAYS</b>"]
        AppDesign["Application Design<br/><b>CONDITIONAL</b>"]
        UnitsG["Units Generation<br/><b>CONDITIONAL</b>"]
    end
    
    subgraph CONSTRUCTION["🟢 CONSTRUCTION PHASE"]
        FD["Functional Design<br/><b>CONDITIONAL</b>"]
        NFRA["NFR Requirements<br/><b>CONDITIONAL</b>"]
        NFRD["NFR Design<br/><b>CONDITIONAL</b>"]
        ID["Infrastructure Design<br/><b>CONDITIONAL</b>"]
        CG["Code Generation<br/><b>ALWAYS</b>"]
        BT["Build and Test<br/><b>ALWAYS</b>"]
    end
    
    subgraph OPERATIONS["🟡 OPERATIONS PHASE"]
        OPS["Operations<br/><b>PLACEHOLDER</b>"]
    end
    
    Start --> WD
    WD -.-> RE
    WD --> RA
    RE --> RA
    
    RA -.-> Stories
    RA --> WP
    Stories --> WP
    
    WP -.-> AppDesign
    WP -.-> UnitsG
    AppDesign -.-> UnitsG
    UnitsG --> FD
    FD -.-> NFRA
    NFRA -.-> NFRD
    NFRD -.-> ID
    
    WP --> CG
    FD --> CG
    NFRA --> CG
    NFRD --> CG
    ID --> CG
    CG -.->|Next Unit| FD
    CG --> BT
    BT -.-> OPS
    BT --> End(["Complete"])
    
    style WD fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RA fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style WP fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style CG fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style BT fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style OPS fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style RE fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style Stories fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style AppDesign fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style UnitsG fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style FD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRA fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style ID fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style INCEPTION fill:#BBDEFB,stroke:#1565C0,stroke-width:3px, color:#000
    style CONSTRUCTION fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px, color:#000
    style OPERATIONS fill:#FFF59D,stroke:#F57F17,stroke-width:3px, color:#000
    style Start fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style End fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    linkStyle default stroke:#333,stroke-width:2px
```

### 3.2 Text Alternative (Flow Structure)

```
Phase 1: INCEPTION
├── Stage 1: Workspace Detection (ALWAYS)
│   ├── Check for existing aidlc-state.md
│   ├── Scan workspace for existing code
│   └── Determine brownfield/greenfield
├── Stage 2: Reverse Engineering (CONDITIONAL - Brownfield only)
│   ├── Analyze all packages and components
│   ├── Generate business overview
│   ├── Generate architecture documentation
│   ├── Generate code structure documentation
│   ├── Generate API documentation
│   ├── Generate component inventory
│   ├── Generate technology stack documentation
│   └── Generate dependencies documentation
├── Stage 3: Requirements Analysis (ALWAYS - Adaptive depth)
│   ├── Analyze user request (intent analysis)
│   ├── Determine requirements depth (minimal/standard/comprehensive)
│   ├── Ask clarifying questions (if needed)
│   └── Generate requirements document
├── Stage 4: User Stories (CONDITIONAL)
│   ├── Part 1 - Planning: Create story plan with questions
│   └── Part 2 - Generation: Generate stories and personas
├── Stage 5: Workflow Planning (ALWAYS)
│   ├── Determine which phases to execute
│   ├── Determine depth level for each phase
│   └── Generate workflow visualization
├── Stage 6: Application Design (CONDITIONAL)
│   ├── Identify new components/services
│   ├── Define component methods and business rules
│   └── Clarify component dependencies
└── Stage 7: Units Generation (CONDITIONAL)
    ├── Decompose system into units of work
    └── Define unit dependencies

Phase 2: CONSTRUCTION
├── Per-Unit Loop (for each unit):
│   ├── Functional Design (CONDITIONAL)
│   ├── NFR Requirements (CONDITIONAL)
│   ├── NFR Design (CONDITIONAL)
│   ├── Infrastructure Design (CONDITIONAL)
│   └── Code Generation (ALWAYS)
│       ├── Part 1 - Planning: Create code generation plan
│       └── Part 2 - Generation: Execute approved plan
└── Build and Test (ALWAYS)
    ├── Build instructions for all units
    ├── Unit test execution
    ├── Integration test execution
    └── Performance test execution (if applicable)

Phase 3: OPERATIONS (PLACEHOLDER)
└── Deployment and monitoring (future expansion)
```

---

## 4. Directory Structure for AI-DLC

### 4.1 Required Project Structure

```
<project-root>/
├── .clinerules/                    # Cline rules (core workflow)
│   └── core-workflow.md
├── .aidlc-rule-details/            # Rule details (referenced by core workflow)
│   ├── common/                     # Common rules (process-overview, content-validation, etc.)
│   ├── inception/                  # Inception phase rules
│   ├── construction/               # Construction phase rules
│   ├── extensions/                 # Optional extensions (security, testing, etc.)
│   └── operations/                 # Operations phase rules
├── aidlc-docs/                     # 📄 DOCUMENTATION ONLY
│   ├── inception/                  # 🔵 INCEPTION PHASE
│   │   ├── plans/                  # Plan files
│   │   ├── reverse-engineering/    # Brownfield only
│   │   ├── requirements/           # Requirements docs
│   │   ├── user-stories/           # User stories
│   │   └── application-design/     # Application design
│   ├── construction/               # 🟢 CONSTRUCTION PHASE
│   │   ├── plans/                  # Plan files
│   │   ├── {unit-name}/            # Per-unit artifacts
│   │   └── build-and-test/         # Build and test instructions
│   ├── operations/                 # 🟡 OPERATIONS PHASE (placeholder)
│   ├── aidlc-state.md              # State tracking
│   └── audit.md                    # Complete audit trail
└── src/                            # APPLICATION CODE (never in aidlc-docs/)
```

### 4.2 Critical Rules
- **Application code**: Workspace root (NEVER in aidlc-docs/)
- **Documentation**: aidlc-docs/ only
- **Audit trail**: ALL user inputs and AI responses logged in audit.md

---

## 5. Integration Steps for ANY Project

### Phase A: Initial Setup (1-2 hours)

| Step | Action | Details |
|------|--------|---------|
| A1 | Download AI-DLC rules | Get latest release from github.com/awslabs/aidlc-workflows |
| A2 | Install core workflow | Copy core-workflow.md to .clinerules/ (Cline) or equivalent |
| A3 | Install rule details | Copy .aidlc-rule-details/ to project root |
| A4 | Verify setup | Check rules are loaded in your IDE/agent |
| A5 | Create aidlc-docs/ | Create directory structure with state and audit files |

### Phase B: First AI-DLC Run (2-4 hours)

| Step | Action | Details |
|------|--------|---------|
| B1 | Start with "Using AI-DLC, ..." | Invoke the workflow with your request |
| B2 | Workspace Detection | AI analyzes your project (brownfield/greenfield) |
| B3 | Reverse Engineering | AI generates architecture, code structure, API docs |
| B4 | Requirements Analysis | Answer structured questions in question files |
| B5 | Workflow Planning | Review and approve execution plan |
| B6 | Execute plan | Code generation with approval gates |

### Phase C: Ongoing Usage (Continuous)

| Step | Action | Details |
|------|--------|---------|
| C1 | Use "Using AI-DLC, ..." prefix | For every development request |
| C2 | Review artifacts | Approve each stage before proceeding |
| C3 | Update extensions | Add custom rules (security, compliance, etc.) |
| C4 | Maintain audit trail | All decisions logged in audit.md |
| C5 | Resume sessions | Use aidlc-state.md to continue work |

---

## 6. AI-DLC Integration for Your Project

### 6.1 Your Project's Tech Stack (Detected)

| Category | Technology |
|----------|-----------|
| Framework | React 19 + TypeScript |
| Build | Vite 6 |
| UI | MUI 9, Tailwind CSS 4 |
| State | Redux Toolkit, Zustand, React Query |
| Backend | Firebase (Firestore, Auth) |
| Documents | Syncfusion DocumentEditor, PDF.js |
| Testing | Vitest, Storybook, Playwright |
| Charts | ApexCharts, Recharts |

### 6.2 Recommended AI-DLC Workflow for Your Project

```
For EVERY feature request in [Project Name]:

1. Start: "Using AI-DLC, [feature request]"
2. Workspace Detection → Brownfield detected
3. Reverse Engineering → Load existing artifacts (or generate if stale)
4. Requirements Analysis → Answer questions in requirements-questions.md
5. Workflow Planning → Review execution plan
6. Per-Unit Loop:
   - Functional Design → For new business logic
   - NFR Requirements → For performance/security needs
   - Code Generation → Generate React components, hooks, services
7. Build and Test → Run vitest, build, lint
```

### 6.3 Extension: Moon 60-40 Model

Your project has the **Moon 60-40 extension** available:
- **AI automates 60%** of the work
- **Human controls 40%** with approval gates at every stage
- Recommended for production-quality React development

---

## 7. Roadmap Timeline

### Phase 1: Foundation (Week 1)
- [x] Install AI-DLC rules (.clinerules/, .aidlc-rule-details/)
- [x] Create aidlc-docs/ structure
- [ ] Run first full AI-DLC workflow on a small feature
- [ ] Generate reverse engineering artifacts for the full codebase

### Phase 2: Adoption (Week 2-3)
- [ ] Use AI-DLC for all new feature development
- [ ] Create custom extensions for React-specific rules
- [ ] Set up Storybook integration with AI-DLC workflow
- [ ] Establish testing standards (Vitest + Playwright)

### Phase 3: Optimization (Week 4+)
- [ ] Review and refine AI-DLC workflow based on experience
- [ ] Add security extension (if needed)
- [ ] Add performance/NFR rules for React
- [ ] Set up CI/CD integration with AI-DLC artifacts

---

## 8. Key Principles to Remember

1. **Adaptive Execution**: Only execute stages that add value
2. **Transparent Planning**: Always show execution plan before starting
3. **User Control**: You can request stage inclusion/exclusion
4. **Progress Tracking**: Update aidlc-state.md with executed and skipped stages
5. **Complete Audit Trail**: Log ALL user inputs and AI responses in audit.md
6. **Quality Focus**: Complex changes get full treatment, simple changes stay efficient
7. **Content Validation**: Always validate content before file creation

---

## 9. Troubleshooting Common Issues

| Issue | Solution |
|-------|----------|
| Rules not loading | Check file exists in correct location for your platform |
| Rule details not loading | Verify .aidlc-rule-details/ exists with subdirectories |
| Rules not applied in session | Start a new chat session after file changes |
| File encoding issues | Ensure files are UTF-8 encoded |
| Windows path issues | Use forward slashes in markdown files |

---

## 10. Next Steps

1. **Approve this roadmap** to proceed with full AI-DLC integration
2. **Run Reverse Engineering** on your codebase to generate architecture docs
3. **Create requirements documentation** for your project
4. **Start using AI-DLC** for your next feature request

---

*Generated by AI-DLC Workflow | 2026-08-19*
