---
name: prd-flow-skills
version: 1.0.0
description: |
  Complete PRD to Code Development Pipeline.
  Includes PRD review, architecture design, development, code integration, and final review.
  Use when asked to "start PRD flow", "run full pipeline", "PRD to code".
allowed-tools:
  - Bash
  - Read
  - Write
  - AskUserQuestion
  - Skill
  - Task
---

# /prd-flow-skills — PRD to Code Complete Pipeline

Main Orchestrator Agent: Coordinates the complete pipeline from PRD review to architecture design, development, code integration, and final review.

## Quick Start

```bash
/prd-flow              # Start new pipeline
/prd-flow --resume     # Resume from last checkpoint
/prd-flow --phase N    # Start from specific phase (1-5)
```

## Included Skills

| Skill | Phase | Description |
|-------|-------|-------------|
| `/prd-review` | 1 | Product Agent reviews PRD, extracts requirements and fields |
| `/arch-design` | 2 | Architecture Agent designs database schema and architecture |
| `/dev-assign` | 3 | Senior Developer generates code with standards |
| `/code-integrate` | 4 | Code integration and API documentation |
| `/final-review` | 5 | Architecture Agent final code review |
| `/test-prd-flow` | - | Automated testing |

## Pipeline Flow

```
PRD Document
    │
    ▼
/prd-review ──────→ Requirement Doc + Field List
    │
    ▼
/arch-design ─────→ Table Structure JSON + Design Doc
    │
    ▼
/dev-assign ──────→ Coding Standards + Source Code
    │
    ▼
/code-integrate ──→ API Documentation
    │
    ▼
/final-review ────→ Quality Report
```

## State Management

Pipeline state is saved to `{project_dir}/.prd-flow/state.json`:

```json
{
  "sessionId": "uuid-xxxx",
  "currentPhase": 3,
  "completedPhases": [1, 2],
  "workDir": "/path/to/project/.prd-flow",
  "prdPath": "/path/to/prd.md",
  "outputs": {
    "phase1": {"requirementDoc": "...", "fieldList": "..."},
    "phase2": {"tableStructure": "...", "designDoc": "..."}
  }
}
```

## Tech Stack

- **Backend**: Java Spring Boot
- **Database**: MySQL / PostgreSQL
- **ORM**: MyBatis-Plus
- **Auth**: JWT
- **Encryption**: BCrypt

## Error Handling

| Error | Handling |
|-------|----------|
| PRD file not found | Prompt user for correct path |
| Prerequisite phase not complete | Prompt to complete prerequisites |
| Skill execution failed | Save state, prompt manual handling |

## Installation

```bash
# Clone or copy to Claude Code skills directory
git clone https://github.com/KamisatoAyanami/prd-flow-skills.git
cp -r prd-flow-skills ~/.claude/skills/
```

## Author

**KamisatoAyanami**

## License

MIT License