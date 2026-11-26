# Component Inventory

## Application Packages

The AI-DLC plugin is a single logical application composed of rule/documentation packages:

- **.clinerules/** — Workflow Engine — Defines the authoritative AI-DLC workflow rules interpreted by Cline (4 files)
- **.aidlc-rule-details/** — Stage Instructions — Provides stage-by-stage detailed instructions for each workflow phase (19 files across 5 subdirectories)
- **aidlc-docs/** — Project Documentation & State — Stores state tracking, audit trail, and phase-specific artifacts
- **Root Documentation** — README.md, PLUGIN-README.md, SETUP.md — Human-readable installation and usage docs

## Infrastructure Packages

- **None** — The plugin has no infrastructure packages. There is no CDK, Terraform, CloudFormation, deployment scripts, or infrastructure-as-code.

## Shared Packages

- **None** — The plugin has no shared packages (no models, utilities, or client libraries). It is entirely self-contained Markdown rules and documentation.

## Test Packages

- **None** — The plugin has no test packages. There is no unit, integration, or load test code.

## Total Count

- **Total Packages**: 4
- **Application**: 4 (.clinerules/, .aidlc-rule-details/, aidlc-docs/, Root Documentation)
- **Infrastructure**: 0
- **Shared**: 0
- **Test**: 0