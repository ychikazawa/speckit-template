# speckit-template

A template repository for [Speckit](https://github.com/github/spec-kit) configured with GitHub Copilot and PowerShell.

## Overview

This template provides a configuration to leverage Speckit workflows with GitHub Copilot Agent Mode. Practice Specification-Driven Development with AI assistance.

## Structure

```
.github/
├── agents/           # GitHub Copilot Agent definition files
│   ├── speckit.analyze.agent.md
│   ├── speckit.checklist.agent.md
│   ├── speckit.clarify.agent.md
│   ├── speckit.constitution.agent.md
│   ├── speckit.implement.agent.md
│   ├── speckit.plan.agent.md
│   ├── speckit.specify.agent.md
│   ├── speckit.tasks.agent.md
│   └── speckit.taskstoissues.agent.md
└── prompts/          # Reusable prompt files

.specify/
├── memory/           # Project context and memory
├── scripts/
│   └── powershell/   # PowerShell scripts
│       ├── check-prerequisites.ps1
│       ├── common.ps1
│       ├── create-new-feature.ps1
│       ├── setup-plan.ps1
│       └── update-agent-context.ps1
└── templates/        # Document templates
    ├── agent-file-template.md
    ├── checklist-template.md
    ├── plan-template.md
    ├── spec-template.md
    └── tasks-template.md

.vscode/
└── settings.json     # VS Code / GitHub Copilot settings
```

## Agents

| Agent | Description |
|-------|-------------|
| `speckit.constitution` | Create or update the project constitution |
| `speckit.specify` | Create feature specifications from natural language |
| `speckit.plan` | Build technical plans from specifications |
| `speckit.tasks` | Generate task lists from plans |
| `speckit.implement` | Execute implementation based on tasks |
| `speckit.clarify` | Clarify specification requirements |
| `speckit.analyze` | Analyze the codebase |
| `speckit.checklist` | Manage checklists |
| `speckit.taskstoissues` | Convert tasks to GitHub Issues |

## Usage

### Prerequisites

- [VS Code](https://code.visualstudio.com/)
- [GitHub Copilot](https://github.com/features/copilot) subscription
- PowerShell 5.1 or later

### Setup

1. Create a new repository using this template
2. Open the repository in VS Code
3. Invoke agents in GitHub Copilot Chat

### Basic Workflow

1. **Set up Constitution**: Define project principles with `@speckit.constitution`
2. **Create Specification**: Generate feature specs with `@speckit.specify <feature description>`
3. **Build Plan**: Create technical plans with `@speckit.plan`
4. **Generate Tasks**: Create task lists with `@speckit.tasks`
5. **Implement**: Execute tasks with `@speckit.implement`

## License

This template is based on the Speckit project.