# Dependencies

## Internal Dependencies

The AI-DLC plugin is a documentation-driven system. The internal dependency graph shows how rule files reference each other within the plugin.

```mermaid
flowchart TD
    CW["core-workflow.md"]
    AW["AI-DLC-Workflow-React-v4.md"]
    DS["daily-summary.md"]
    RS["react-soc.md"]
    
    PO["process-overview.md"]
    DL["depth-levels.md"]
    QF["question-format-guide.md"]
    SC["session-continuity.md"]
    CV["content-validation.md"]
    WM["welcome-message.md"]
    
    WD["workspace-detection.md"]
    RE["reverse-engineering.md"]
    RA["requirements-analysis.md"]
    US["user-stories.md"]
    WP["workflow-planning.md"]
    AD["application-design.md"]
    UG["units-generation.md"]
    
    FD["functional-design.md"]
    NFRA["nfr-requirements.md"]
    CG["code-generation.md"]
    BT["build-and-test.md"]
    
    OPT["moon60-40.opt-in.md"]
    OPT2["moon60-40.md"]
    OPS["operations.md"]
    
    CW -.->|"same content"| AW
    CW -.->|"references"| PO
    CW -.->|"references"| DL
    CW -.->|"references"| QF
    CW -.->|"references"| SC
    CW -.->|"references"| CV
    CW -.->|"references"| WM
    
    WD -->|"output drives"| RE
    RE -->|"output consumed by"| RA
    RA -->|"output consumed by"| US
    US -->|"output consumed by"| WP
    WP -->|"controls execution"| AD
    WP -->|"controls execution"| UG
    WP -->|"controls execution"| CG
    
    UG -->|"unit-driven"| FD
    FD -->|"feeds"| CG
    NFRA -->|"feeds"| CG
    CG -->|"output tested by"| BT
    
    RA -.->|"opt-in scan"| OPT
    OPT -->|"deferred loading"| OPT2
    
    style CW fill:#4CAF50,stroke:#1B5E20,stroke-width:2px,color:#fff
    style RA fill:#4CAF50,stroke:#1B5E20,stroke-width:2px,color:#fff
    style WP fill:#4CAF50,stroke:#1B5E20,stroke-width:2px,color:#fff
    style CG fill:#4CAF50,stroke:#1B5E20,stroke-width:2px,color:#fff
    style BT fill:#4CAF50,stroke:#1B5E20,stroke-width:2px,color:#fff
```

### .clinerules/core-workflow.md depends on .aidlc-rule-details/common/*
- **Type**: Runtime (documentation reference)
- **Reason**: Core workflow references common rules (depth levels, question format, process overview, session continuity) for implementation details

### .aidlc-rule-details/inception/workspace-detection.md drives .aidlc-rule-details/inception/reverse-engineering.md
- **Type**: Runtime (workflow dependency)
- **Reason**: Workspace detection determines if the project is brownfield; brownfield triggers Reverse Engineering

### .aidlc-rule-details/inception/reverse-engineering.md feeds .aidlc-rule-details/inception/requirements-analysis.md
- **Type**: Runtime (workflow dependency)
- **Reason**: Requirements Analysis loads reverse engineering artifacts (architecture.md, component-inventory.md, technology-stack.md) to understand the existing system

### .aidlc-rule-details/inception/requirements-analysis.md feeds .aidlc-rule-details/inception/user-stories.md
- **Type**: Runtime (workflow dependency)
- **Reason**: User stories convert requirements into user-centered narratives

### .aidlc-rule-details/inception/* feeds .aidlc-rule-details/inception/workflow-planning.md
- **Type**: Runtime (workflow dependency)
- **Reason**: Workflow Planning loads all prior context (reverse engineering, requirements, stories) to determine which phases execute

### .aidlc-rule-details/inception/workflow-planning.md controls construction stages
- **Type**: Runtime (workflow dependency)
- **Reason**: Execution plan controls whether Application Design, Units Generation, Functional Design, NFR, and Code Generation execute

### .aidlc-rule-details/inception/requirements-analysis.md uses extensions opt-in
- **Type**: Runtime (deferred loading)
- **Reason**: Requirements Analysis scans *.opt-in.md files; if opted in, loads the full extension rules (moon60-40.opt-in.md → moon60-40.md)

## External Dependencies

The plugin itself has zero external dependencies. The following external tools are required for the plugin to function as a workflow system:

### Cline (VS Code Extension)
- **Version**: Current
- **Purpose**: AI agent runtime that loads .clinerules/ and executes the workflow
- **License**: Open source (VS Code extension)

### DeepSeek V4 Flash (AI Model)
- **Version**: Free tier
- **Purpose**: Primary execution model for interpreting and following AI-DLC rules
- **License**: Free tier service

### Git (Version Control)
- **Version**: Current
- **Purpose**: Version control for the plugin repository; referenced by session continuity (Git Status)
- **License**: Open source (GPL)

### Target Project Dependencies (project-agnostic, optional)
- **React** — React 19 — Frontend framework the workflow guides development for
- **Redux Toolkit / Zustand** — Project-specific — Optional state management
- **React Router** — Project-specific — Optional routing
- **Tailwind CSS** — Project-specific — Optional styling
- **TypeScript** — Latest — Target language