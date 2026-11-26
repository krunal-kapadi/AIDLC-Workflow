# AI-DLC (AI-Driven Development Life Cycle)

> **Author**: joiiemoon — Jainil K

> **AI-Driven Development Life Cycle** — A portable, folder-based workflow plugin for **React + TypeScript** projects, optimized for **Cline + DeepSeek V4 Flash**.

## What Is This?

AI-DLC is a **drop-in workflow plugin** that you copy into any React (or similar) project. It gives you:

- **Adaptive workflow** — automatically adjusts depth based on task complexity
- **Approval gates** — human review at every critical decision point
- **Complete audit trail** — every request and decision is logged in `aidlc-docs/audit.md`
- **Session continuity** — resume work seamlessly across chat sessions
- **Separation of concerns** — React-specific code quality rules included

## How to Install

### Option 1: Git Clone (Recommended)

Clone the plugin into your project and copy the required directories:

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

> 📖 **Full setup guide**: See [SETUP.md on GitHub](https://github.com/joiieemoon/joiie-devorbit-ai/blob/main/SETUP.md) or the local [SETUP.md](./SETUP.md) for detailed step-by-step instructions.

### Option 2: Git Submodule (Track Updates)

```bash
# From inside your project root
git submodule add https://github.com/joiieemoon/joiie-devorbit-ai.git .aidlc

# Copy the three required directories into your project
cp -r .aidlc/.clinerules/ ./
cp -r .aidlc/.aidlc-rule-details/ ./
cp -r .aidlc/aidlc-docs/ ./
```

### Option 3: Manual Copy

**Copy three directories** into your project root:

```bash
cp -r .clinerules/ <your-project>/
cp -r .aidlc-rule-details/ <your-project>/
cp -r aidlc-docs/ <your-project>/
```

See **[SETUP.md](./SETUP.md)** for detailed instructions.

## How to Use

Prefix any request with **"Using AI-DLC"**:

```
Using AI-DLC, add a dark mode toggle to the header
```

### Modes

| Keyword | Mode | Description |
|---------|-------|-------------|
| `full` (default) | **Full** | Complete workflow with planning, approval gates, verification |
| `lite` | **Lite** | Direct implementation, minimal ceremony |
| `sandbox` | **Sandbox** | Experimental/disposable, no logging |
| `debug` | **Debug** | Investigate and fix issues |
| `review` | **Review** | Code review only, no changes |
| `doc` | **Doc** | Documentation only |
| `dry run` | **Dry-Run** | Show plan only, no changes |
| `batch` | **Batch** | Multiple tasks in sequence |
| `discuss` | **Discussion** | Explain only, no code |

### Modifiers

| Keyword | Modifier | Effect |
|----------|-----------|--------|
| `private` | **Private** | Suppress all AI-DLC logging (no audit/state entries) |
| `terse` | **Terse** | Shorten output to 1-2 lines |

## Directory Structure

```
<project-root>/
├── .clinerules/                    # Cline rules (workflow engine)
│   ├── core-workflow.md
│   ├── react-soc.md
│   └── daily-summary.md
├── .aidlc-rule-details/       # Stage-by-stage instructions
│   ├── common/                      # Shared rules
│   ├── inception/                   # Planning phase rules
│   ├── construction/               # Implementation rules
│   ├── extensions/                   # Optional extensions
│   │   └── reactjs11/                # Moon 60-40 model
│   └── operations/                 # Deployment (placeholder)
├── aidlc-docs/                     # Project documentation & state
│   ├── aidlc-state.md              # State tracking (template)
│   ├── audit.md                    # Audit trail (template)
│   ├── ai-dlc-integration-roadmap.md
│   ├── ai-dlc-workflow-diagram.md
│   ├── inception/                  # Phase docs
│   ├── construction/               # Phase docs
│   └── operations/                 # Phase docs
└── src/                            # Your application code
```

## The Three-Phase Lifecycle

```
🔵 INCEPTION     →     🟢 CONSTRUCTION     →     🟡 OPERATIONS
Planning &              Design, Implementation    Deployment &
Architecture               & Test                       Monitoring (future)
```

| Phase | Always | Conditional |
|-------|---------|---------------|
| **INCEPTION** | Workspace Detection, Requirements Analysis, Workflow Planning | Reverse Engineering, User Stories, Application Design, Units Generation |
| **CONSTRUCTION** | Code Generation, Build and Test | Functional Design, NFR Requirements, NFR Design, Infrastructure Design |
| **OPERATIONS** | — | Operations (placeholder) |

## Extensions

- **Moon 60-40** (`extensions/reactjs11/`) — AI automates 60%, humans control 40% with approval gates at every stage. Opt-in during Requirements Analysis.

## License

This is a workflow template. Adapt freely for your projects.