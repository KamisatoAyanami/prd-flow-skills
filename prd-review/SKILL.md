---
name: prd-review
version: 1.0.0
description: |
  Product Agent reviews PRD, understands requirements, and extracts fields.
  Input: PRD document path (Markdown format)
  Output: Requirement Analysis Doc + Field List
  Use when asked to "review PRD", "analyze requirements", "extract fields from PRD".
allowed-tools:
  - Bash
  - Read
  - Write
  - AskUserQuestion
---

# /prd-review — PRD Review & Requirement Analysis

Product Agent role: Review PRD documents, understand requirements, and extract field lists.

## Initialization

```bash
# Working directory
_WORK_DIR="${CLAUDE_PROJECT_DIR:-$(pwd)}/.prd-flow"
_STATE_FILE="$_WORK_DIR/state.json"

# Create working directory
mkdir -p "$_WORK_DIR"

# Update status
echo '{"phase":1,"status":"in_progress","startedAt":"'"$(date -u +%Y-%m-%dT%H:%M:%SZ)"'"}' >> "$_STATE_FILE"
```

## Step 1: Get PRD Document Path

Use AskUserQuestion:

> Please provide the path to your PRD document (Markdown format):
> - The document should contain feature requirements, business rules, and data fields
> - If you have prototype images, you can provide them later

## Step 2: Get Prototype Path (Optional)

Use AskUserQuestion:

> Do you have prototype images? (Optional)
> - Provide image path if available
> - Skip if not available

Options:
- A) Yes, provide prototype path
- B) No prototype, continue without

## Step 3: Read and Analyze PRD

### 3.1 Read PRD Document

Use Read tool to read the PRD file.

### 3.2 Extract Information

Analyze and extract:

1. **Functional Modules**
   - Module name
   - Feature description
   - Business priority

2. **Business Flows**
   - Flow name
   - Trigger conditions
   - Steps involved
   - Expected outcomes

3. **Data Fields**
   - Field name
   - Field type (String, Integer, DateTime, etc.)
   - Required/Optional
   - Validation rules
   - Source (user input, system generated, etc.)

### 3.3 Analyze Prototype (if provided)

If prototype image is provided:
- Compare with PRD requirements
- Identify UI elements and their corresponding fields
- Note any inconsistencies

## Step 4: Evaluate Logical Rigor

Assess the PRD on:

| Criteria | Questions |
|----------|-----------|
| Completeness | Are all user scenarios covered? |
| Consistency | Are there contradictions between requirements? |
| Feasibility | Are there technically impossible requirements? |
| Clarity | Are requirements unambiguous? |

**Scoring:**
- 9-10: Excellent, ready for development
- 7-8: Good, minor clarifications needed
- 5-6: Acceptable, some gaps to address
- <5: Needs revision before proceeding

## Step 5: Generate Requirement Analysis Document

Write to `{work_dir}/需求分析文档.md`:

```markdown
# Requirement Analysis Document

Generated: {timestamp}
PRD Path: {prd_path}

## 1. Project Overview

{project background and objectives}

## 2. Functional Modules

### 2.1 {Module Name}

**Description:** {feature description}

**Priority:** P0/P1/P2

**Business Rules:**
1. {rule 1}
2. {rule 2}

**Related Flows:**
- {flow 1}
- {flow 2}

## 3. Business Flows

### 3.1 {Flow Name}

**Trigger:** {trigger condition}

**Steps:**
1. {step 1}
2. {step 2}
3. {step 3}

**Outcome:** {expected result}

## 4. Logical Rigor Assessment

| Criteria | Score | Notes |
|----------|-------|-------|
| Completeness | 8/10 | {notes} |
| Consistency | 9/10 | {notes} |
| Feasibility | 9/10 | {notes} |
| Clarity | 8/10 | {notes} |
| **Overall** | **8.5/10** | |

## 5. Clarification Questions

1. {question 1}
2. {question 2}
```

## Step 6: Generate Field List

Write to `{work_dir}/字段清单.md`:

```markdown
# Field List

Generated: {timestamp}

## {Module Name}

| Field Name | Type | Required | Validation | Source | Notes |
|------------|------|----------|------------|--------|-------|
| id | Long | Yes | Auto-increment | System | Primary key |
| username | String | Yes | 4-20 chars | User input | Unique |
| password | String | Yes | 6-20 chars | User input | Encrypted |
| email | String | No | Email format | User input | |
| status | Integer | Yes | 0 or 1 | System | 0=disabled, 1=enabled |
| created_at | DateTime | Yes | - | System | Auto-generated |
| updated_at | DateTime | Yes | - | System | Auto-updated |
```

## Step 7: Update State File

```bash
echo '{"phase":1,"status":"completed","outputs":{"requirementDoc":"需求分析文档.md","fieldList":"字段清单.md"},"completedAt":"'"$(date -u +%Y-%m-%dT%H:%M:%SZ)"'"}' >> "$_STATE_FILE"
```

## Step 8: Confirm Continue

Use AskUserQuestion:

> **Phase 1 Complete**
>
> Generated:
> - Requirement Analysis Document
> - Field List
>
> Logical Rigor Score: X/10
>
> Next: Architecture Design
>
> Continue?

Options:
- A) Continue to next phase
- B) Review generated documents
- C) Ask clarification questions
- D) Exit (save progress)

## Error Handling

| Error | Handling |
|-------|----------|
| PRD file not found | Prompt user for correct path |
| Empty PRD content | Notify user, cannot proceed |
| Invalid file format | Request Markdown format |

## Completion Status

- **DONE** — Successfully generated analysis documents
- **NEEDS_CLARIFICATION** — PRD has gaps requiring user input
- **BLOCKED** — Cannot proceed due to missing information

---

**Author:** KamisatoAyanami