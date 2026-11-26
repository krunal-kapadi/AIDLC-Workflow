# AI-DLC Plugin Setup Guide

> **AI-DLC (AI-Driven Development Life Cycle)** — A lightweight, adaptive workflow for React + TypeScript development, optimized for **Cline + DeepSeek V4 Flash**.

## Quick Start: Add AI-DLC to Any Project

AI-DLC is a **folder-based plugin**. To add it to any React or similar project, simply copy these three directories into your project root:

```
<your-project-root>/
├── .clinerules/              # Cline rules (workflow engine)
├── .aidlc-rule-details/      # Rule details (stage-by-stage instructions)
└── aidlc-docs/               # Documentation & state tracking (template files)
```

### Option A: Git Clone (Recommended)

Clone the plugin directly from GitHub into your project and copy the required directories:

```bash
# From inside your project root
git clone https://github.com/joiieemoon/joiie-devorbit-ai.git .aidlc-tmp

# Copy the three required directories into your project
cp -r .aidlc-tmp/.clinerules/ ./
cp -r .aidlc-tmp/.aidlc-rule-details/ ./
cp -r .aidlc-tmp/aidlc-docs/ ./

# Clean up the temporary clone
rm -rf .aidlc-tmp
```

**Windows (PowerShell):**

```powershell
# From inside your project root
git clone https://github.com/joiieemoon/joiie-devorbit-ai.git .aidlc-tmp

# Copy the three required directories into your project
Copy-Item -Path ".aidlc-tmp\.clinerules" -Destination "./" -Recurse
Copy-Item -Path ".aidlc-tmp\.aidlc-rule-details" -Destination "./" -Recurse
Copy-Item -Path ".aidlc-tmp\aidlc-docs" -Destination "./" -Recurse

# Clean up the temporary clone
Remove-Item -Path ".aidlc-tmp" -Recurse -Force
```

### Option B: Manual Copy

Copy all three directories from this repository into your project root:

```bash
# From this repository's root, copy to your project:
cp -r .clinerules/ <your-project-root>/
cp -r .aidlc-rule-details/ <your-project-root>/
cp -r aidlc-docs/ <your-project-root>/
```

Or on Windows (PowerShell):

```powershell
Copy-Item -Path ".clinerules" -Destination "<your-project-root>" -Recurse
Copy-Item -Path ".aidlc-rule-details" -Destination "<your-project-root>" -Recurse
Copy-Item -Path "aidlc-docs" -Destination "<your-project-root>" -Recurse
```

### Step 2: Verify Installation

After copying, your project should have this structure:

```
<your-project-root>/
├── .clinerules/
│   ├── AI-DLC-Workflow-React-v4.md   # Main workflow rules
│   ├── core-workflow.md               # Authoritative workflow (same content)
│   ├── daily-summary.md               # Daily report generator
│   └── react-soc.md                   # React Separation of Concerns
├── .aidlc-rule-details/
│   ├── common/                        # Common rules (process, validation, etc.)
│   ├── inception/                     # Inception phase rules
│   ├── construction/                  # Construction phase rules
│   ├── extensions/                    # Optional extensions (React, etc.)
│   └── operations/                    # Operations phase rules
├── aidlc-docs/
│   ├── aidlc-state.md                 # State tracking (template)
│   ├── audit.md                       # Audit trail (template)
│   ├── inception/                     # Inception phase docs
│   ├── construction/                  # Construction phase docs
│   └── operations/                    # Operations phase docs
└── src/                               # Your application code
```

### Step 3: Start Using AI-DLC

In your Cline chat, prefix any request with **"Using AI-DLC"** to activate the workflow:

```
Using AI-DLC, add a dark mode toggle to the header
```

The workflow will:
1. Detect your project (brownfield/greenfield)
2. Analyze requirements
3. Create an execution plan
4. Generate code with approval gates
5. Build and test

### Step 4: (Optional) Install Extensions

Extensions live in `.aidlc-rule-details/extensions/`. The `reactjs11/` extension (Moon 60-40 model) is included by default. You can:

- **Keep it**: The Moon 60-40 opt-in question will appear during Requirements Analysis
- **Remove it**: Delete `.aidlc-rule-details/extensions/reactjs11/` to skip the 60-40 model
- **Add more**: Create new subdirectories under `extensions/` for custom rules

---

## What Each Directory Does

| Directory | Purpose | When It's Used |
|---|---|---|
| `.clinerules/` | Core workflow rules loaded by Cline | Every AI-DLC session |
| `.aidlc-rule-details/` | Stage-by-stage execution instructions | Referenced by the workflow engine |
| `aidlc-docs/` | Project state, audit trail, and phase artifacts | Updated as work progresses |

## Directory Structure Reference

### `.clinerules/` — Workflow Engine
- **`AI-DLC-Workflow-React-v4.md`** — Main workflow rules (modes, modifiers, complexity trigger, etc.)
- **`core-workflow.md`** — Authoritative copy of the workflow (same content, referenced by rule details)
- **`daily-summary.md`** — Trigger: `/daily` — generates a non-technical daily progress report
- **`react-soc.md`** — React Separation of Concerns guidelines for code quality

### `.aidlc-rule-details/` — Stage Instructions
- **`common/`** — Shared rules: process overview, content validation, depth levels, question format guide, session continuity, welcome message
- **`inception/`** — Planning phase: workspace detection, reverse engineering, requirements analysis, user stories, workflow planning, application design, units generation
- **`construction/`** — Implementation phase: functional design, NFR requirements, code generation, build and test
- **`extensions/reactjs11/`** — Moon 60-40 development model (60% AI, 40% human oversight)
- **`operations/`** — Deployment and monitoring (placeholder for future expansion)

### `aidlc-docs/` — Project Documentation
- **`aidlc-state.md`** — Current project state (phase, stage, progress, architecture, health)
- **`audit.md`** — Complete audit trail of all user inputs and AI responses
- **`inception/`** — Requirements, reverse engineering, user stories, application design, unit of work
- **`construction/`** — Per-unit design, code generation plans, build and test instructions
- **`operations/`** — Future deployment and monitoring artifacts

---

## Troubleshooting

| Issue | Solution |
|---|---|
| Rules not loading in Cline | Verify `.clinerules/` exists at project root with `core-workflow.md` |
| Workflow not starting | Ensure you prefix requests with "Using AI-DLC" |
| State file not found | The template `aidlc-state.md` will be created automatically on first run |
| Extensions not loading | Check `.aidlc-rule-details/extensions/` directory structure |
| Windows path issues | Use forward slashes in markdown files |

---

## Next Steps

1. **Copy the three directories** to your project root
2. **Open your project in Cline**
3. **Start with**: `Using AI-DLC, [your first feature request]`
4. **Review the execution plan** before code generation begins

For full details on the workflow, see `aidlc-docs/ai-dlc-integration-roadmap.md`.
