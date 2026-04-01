---
name: prd-flow
version: 1.0.0
description: |
  Main orchestrator skill that runs the complete PRD to code pipeline.
  Supports --resume to continue from checkpoint, --phase N to start from specific phase.
  Use when asked to "start PRD flow", "run full pipeline", "PRD to code".
allowed-tools:
  - Bash
  - Read
  - Write
  - AskUserQuestion
  - Skill
  - Task
---

# /prd-flow — PRD to Code Complete Pipeline

Main Orchestrator Agent role: Coordinate the complete pipeline from PRD review to architecture design, development, code integration, and final review.

## Command Line Arguments

```bash
/prd-flow              # Start new pipeline
/prd-flow --resume     # Resume from last checkpoint
/prd-flow --phase N    # Start from specific phase (1-5)
```

## Initialization

```bash
# Working directory
_WORK_DIR="${CLAUDE_PROJECT_DIR:-$(pwd)}/.prd-flow"
_STATE_FILE="$_WORK_DIR/state.json"

# Create working directory
mkdir -p "$_WORK_DIR"

# Check resume mode
_RESUME="false"
_START_PHASE=1

# Parse arguments
if [ -f "$_STATE_FILE" ]; then
  _SAVED_PHASE=$(cat "$_STATE_FILE" | grep -o '"phase":[0-9]*' | head -1 | grep -o '[0-9]*' || echo "0")
  _SAVED_STATUS=$(cat "$_STATE_FILE" | grep -o '"status":"[^"]*"' | head -1 | grep -o '"[^"]*"' | tr -d '"' || echo "unknown")

  if [ "$_SAVED_STATUS" != "completed" ] && [ "$_SAVED_PHASE" -gt 0 ]; then
    echo "Found incomplete pipeline at Phase $_SAVED_PHASE, status: $_SAVED_STATUS"
    echo "Use --resume to continue, or --phase N to start from specific phase"
    _RESUME="true"
    _START_PHASE=$_SAVED_PHASE
  fi
fi

echo "WORK_DIR: $_WORK_DIR"
echo "STATE_FILE: $_STATE_FILE"
echo "RESUME: $_RESUME"
echo "START_PHASE: $_START_PHASE"
```

## State File Format

`{work_dir}/state.json`:

```json
{
  "sessionId": "uuid-xxxx",
  "currentPhase": 1,
  "completedPhases": [],
  "workDir": "/path/to/project/.prd-flow",
  "prdPath": null,
  "prototypePath": null,
  "codeDir": null,
  "outputs": {
    "phase1": null,
    "phase2": null,
    "phase3": null,
    "phase4": null,
    "phase5": null
  },
  "createdAt": "2026-04-01T10:00:00Z",
  "updatedAt": "2026-04-01T10:00:00Z"
}
```

## Phase 1: PRD Review

```
┌─────────────────────────────────────────────────────────────┐
│                    Phase 1: PRD Review                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Input:                                                     │
│  - PRD document path (Markdown format)                      │
│  - Prototype image path (optional)                          │
│                                                             │
│  Output:                                                    │
│  - Requirement Analysis Document                            │
│  - Field List                                               │
│                                                             │
│  Skill: /prd-review                                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Execution Logic

1. Ask user for PRD document path
2. Ask user for prototype path (optional)
3. Call `/prd-review` skill
4. Save state to state.json
5. AskUserQuestion to confirm continue

### State Update

```bash
cat > "$_STATE_FILE" << EOF
{
  "sessionId": "$(uuidgen 2>/dev/null || echo 'session-'$(date +%s))",
  "currentPhase": 1,
  "completedPhases": [],
  "workDir": "$_WORK_DIR",
  "prdPath": "$_PRD_PATH",
  "prototypePath": "$_PROTOTYPE_PATH",
  "codeDir": null,
  "outputs": {
    "phase1": {
      "requirementDoc": "需求分析文档.md",
      "fieldList": "字段清单.md"
    },
    "phase2": null,
    "phase3": null,
    "phase4": null,
    "phase5": null
  },
  "createdAt": "$(date -u +%Y-%m-%dT%H:%M:%SZ)",
  "updatedAt": "$(date -u +%Y-%m-%dT%H:%M:%SZ)"
}
EOF
```

## Phase 2: Architecture Design

```
┌─────────────────────────────────────────────────────────────┐
│                   Phase 2: Architecture Design               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Input:                                                     │
│  - Field List (from Phase 1)                                │
│  - Database type (MySQL/PostgreSQL)                         │
│  - Table structure template (optional)                      │
│                                                             │
│  Output:                                                    │
│  - Table Structure JSON                                     │
│  - Table Structure Excel (optional)                         │
│  - High-Level Design Document                               │
│                                                             │
│  Skill: /arch-design                                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Execution Logic

1. Call `/arch-design` skill
2. Save state to state.json
3. AskUserQuestion to confirm continue

## Phase 3: Task Assignment & Development

```
┌─────────────────────────────────────────────────────────────┐
│              Phase 3: Task Assignment & Development          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Input:                                                     │
│  - High-Level Design Document (from Phase 2)                │
│  - Code repository path                                     │
│  - .rules file path (optional)                              │
│  - CLAUDE.md file path (optional)                           │
│                                                             │
│  Output:                                                    │
│  - Coding Standards                                         │
│  - Task Assignment List                                     │
│  - Source Code (Controller/Service/Repository/Entity/DTO)   │
│                                                             │
│  Skill: /dev-assign                                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Execution Logic

1. Ask user for code repository path
2. Ask user for specification files (optional)
3. Call `/dev-assign` skill
4. Save state to state.json
5. AskUserQuestion to confirm continue

## Phase 4: Code Integration

```
┌─────────────────────────────────────────────────────────────┐
│                   Phase 4: Code Integration                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Input:                                                     │
│  - Source code (from Phase 3)                               │
│  - High-Level Design Document (for comparison)              │
│                                                             │
│  Output:                                                    │
│  - API Documentation                                        │
│                                                             │
│  Skill: /code-integrate                                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Execution Logic

1. Call `/code-integrate` skill
2. Save state to state.json
3. AskUserQuestion to confirm continue

## Phase 5: Final Review

```
┌─────────────────────────────────────────────────────────────┐
│                    Phase 5: Final Review                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Input:                                                     │
│  - All documents                                            │
│  - All code                                                 │
│                                                             │
│  Output:                                                    │
│  - Review Report                                            │
│                                                             │
│  Skill: /final-review                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Execution Logic

1. Call `/final-review` skill
2. Save final state
3. Output completion report

## Completion Report

```
┌─────────────────────────────────────────────────────────────┐
│                    🎉 Pipeline Complete!                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Generated Documents:                                       │
│  ├── Requirement Analysis Document                          │
│  ├── Field List                                            │
│  ├── Table Structure JSON                                  │
│  ├── Table Structure Excel (optional)                      │
│  ├── High-Level Design Document                            │
│  ├── Coding Standards                                      │
│  ├── Task Assignment List                                  │
│  ├── API Documentation                                     │
│  └── Review Report                                         │
│                                                             │
│  Code Quality Score: X.X/10                                │
│                                                             │
│  Output Location: {work_dir}                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## Resume Mechanism

### Resume from Checkpoint

If user exits mid-pipeline, run `/prd-flow --resume`:

1. Read state.json
2. Check `currentPhase`
3. Continue from that phase

### Start from Specific Phase

Run `/prd-flow --phase N`:

1. Check if prerequisite phases are complete
2. If not complete, prompt user
3. If complete, start from specified phase

## Error Handling

| Error | Handling |
|-------|----------|
| State file corrupted | Prompt user to start fresh |
| Prerequisite phase not complete | Prompt to complete prerequisites first |
| Skill execution failed | Save state, prompt manual handling |

## Usage Examples

### Example 1: Start New Pipeline

```
User: /prd-flow

Claude:
Welcome to PRD Flow!

Phase 1: PRD Review
Please provide the PRD document path (Markdown format):
```

### Example 2: Resume from Checkpoint

```
User: /prd-flow --resume

Claude:
Found incomplete pipeline at Phase 3.
Continuing with task assignment & development...
```

### Example 3: Start from Specific Phase

```
User: /prd-flow --phase 2

Claude:
Starting from Phase 2.
Please confirm the following input files are ready:
- Field List

Continue?
```

## Completion Status

- **DONE** — All 5 phases completed
- **PARTIAL** — Some phases complete, can resume
- **BLOCKED** — Phase failed, needs manual handling

---

**Author:** KamisatoAyanami