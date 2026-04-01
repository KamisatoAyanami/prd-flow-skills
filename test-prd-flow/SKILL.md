---
name: test-prd-flow
version: 1.0.0
description: |
  Automated testing skill for PRD Flow pipeline.
  Creates sample PRD documents and tests complete pipeline or individual phases.
  Use when asked to "test prd flow", "validate skills", "run prd flow tests".
allowed-tools:
  - Bash
  - Read
  - Write
  - Grep
  - Glob
  - AskUserQuestion
  - Skill
---

# /test-prd-flow — PRD Flow Automated Testing

Test Agent role: Validate PRD Flow functionality across all phases.

## Initialization

```bash
# Test working directory
_TEST_DIR="${CLAUDE_PROJECT_DIR:-$(pwd)}/.prd-flow-test"
_TEST_PRD="$_TEST_DIR/sample-prd.md"
_TEST_STATE="$_TEST_DIR/.prd-flow/state.json"

# Create test directories
mkdir -p "$_TEST_DIR"
mkdir -p "$_TEST_DIR/.prd-flow"

echo "TEST_DIR: $_TEST_DIR"
echo "TEST_PRD: $_TEST_PRD"
echo "TEST_STATE: $_TEST_STATE"
```

## Step 1: Select Test Mode

Use AskUserQuestion:

> Please select test mode:
>
> - **Full Pipeline Test** — Test all phases from PRD review to final review
> - **Single Phase Test** — Test specific phase functionality
> - **Custom Test** — Test with custom PRD document

Options:
- A) Full Pipeline Test
- B) Single Phase Test
- C) Custom Test

## Step 2: Prepare Test Data

### 2.1 Sample PRD Document

For full pipeline or single phase tests, create sample PRD:

Write to `{test_dir}/sample-prd.md`:

```markdown
# User Management System PRD

## 1. Project Background

Build a user management system with registration, login, and profile management features.

## 2. Functional Requirements

### 2.1 User Registration

**Description:** Users register new accounts via form submission.

**Input Fields:**
- Username (required, 4-20 chars, alphanumeric + underscore)
- Password (required, 6-20 chars)
- Confirm Password (required, must match password)
- Email (optional, email format)
- Phone (optional, 11-digit phone number)

**Business Rules:**
1. Username must be unique
2. Password must be encrypted before storage
3. Auto-login after successful registration

### 2.2 User Login

**Description:** Users authenticate via username and password.

**Input Fields:**
- Username (required)
- Password (required)

**Business Rules:**
1. Validate username and password
2. Return generic error on failure
3. Return Token on success

### 2.3 Get User Info

**Description:** Retrieve user details by ID.

**Input Fields:**
- User ID (path parameter)

**Business Rules:**
1. Requires authentication
2. Return user info (without password)
3. Return 404 if user not found

### 2.4 Update User Info

**Description:** Users update their own information.

**Input Fields:**
- User ID (path parameter)
- Email (optional)
- Phone (optional)

**Business Rules:**
1. Users can only update their own info
2. Validate email format
3. Validate phone format

## 3. Non-Functional Requirements

### 3.1 Security Requirements
- Password encryption using BCrypt
- JWT authentication for APIs
- SQL injection prevention

### 3.2 Performance Requirements
- API response time < 200ms
- Support concurrent requests

## 4. Data Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | Long | Yes | User ID, auto-increment |
| username | String | Yes | Username, unique |
| password | String | Yes | Password, encrypted |
| email | String | No | Email address |
| phone | String | No | Phone number |
| status | Integer | Yes | Status: 0-disabled, 1-enabled |
| created_at | DateTime | Yes | Creation time |
| updated_at | DateTime | Yes | Update time |
```

### 2.2 Sample Table Structure Template

Write to `{test_dir}/table-template.json`:

```json
{
  "namingConvention": {
    "table": "snake_case",
    "field": "snake_case",
    "primaryKey": "id",
    "foreignKey": "{table}_id"
  },
  "commonFields": [
    {"name": "id", "type": "BIGINT", "primaryKey": true, "autoIncrement": true},
    {"name": "created_at", "type": "DATETIME", "defaultValue": "CURRENT_TIMESTAMP"},
    {"name": "updated_at", "type": "DATETIME", "defaultValue": "CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP"}
  ]
}
```

## Step 3: Execute Tests

### 3.1 Full Pipeline Test

Execute complete pipeline test:

```bash
# 1. Test /prd-review
echo "===== Testing /prd-review ====="
# Call Skill: /prd-review
# Verify output files exist

# 2. Test /arch-design
echo "===== Testing /arch-design ====="
# Call Skill: /arch-design
# Verify output files exist

# 3. Test /dev-assign
echo "===== Testing /dev-assign ====="
# Call Skill: /dev-assign
# Verify code files generated

# 4. Test /code-integrate
echo "===== Testing /code-integrate ====="
# Call Skill: /code-integrate
# Verify API documentation generated

# 5. Test /final-review
echo "===== Testing /final-review ====="
# Call Skill: /final-review
# Verify Review report generated
```

### 3.2 Single Phase Test

Based on user selection, test specific phase:

| Phase | Skill | Test Content |
|-------|-------|--------------|
| 1 | /prd-review | PRD parsing, field extraction |
| 2 | /arch-design | Table structure design, high-level design |
| 3 | /dev-assign | Coding standards generation, code generation |
| 4 | /code-integrate | API documentation generation |
| 5 | /final-review | Code quality check |

### 3.3 Test Checkpoints

After each phase test, run checks:

```bash
# Checkpoint function
check_output() {
  local file=$1
  local description=$2

  if [ -f "$file" ]; then
    echo "✅ PASS: $description ($file)"
    return 0
  else
    echo "❌ FAIL: $description ($file not found)"
    return 1
  fi
}

# Phase 1 checks
check_output "$_TEST_DIR/.prd-flow/需求分析文档.md" "Requirement Analysis Document"
check_output "$_TEST_DIR/.prd-flow/字段清单.md" "Field List"

# Phase 2 checks
check_output "$_TEST_DIR/.prd-flow/表结构.json" "Table Structure JSON"
check_output "$_TEST_DIR/.prd-flow/概要设计文档.md" "High-Level Design Document"

# Phase 3 checks
check_output "$_TEST_DIR/.prd-flow/编码规范.md" "Coding Standards"
check_output "$_TEST_DIR/.prd-flow/任务分配清单.md" "Task Assignment List"

# Phase 4 checks
check_output "$_TEST_DIR/.prd-flow/接口详细设计文档.md" "API Documentation"

# Phase 5 checks
check_output "$_TEST_DIR/.prd-flow/Review报告.md" "Review Report"
```

## Step 4: Validate Output Content

### 4.1 Validate JSON Format

```bash
# Validate table structure JSON format
if command -v jq &> /dev/null; then
  jq empty "$_TEST_DIR/.prd-flow/表结构.json" 2>/dev/null
  if [ $? -eq 0 ]; then
    echo "✅ PASS: Table structure JSON format valid"
  else
    echo "❌ FAIL: Table structure JSON format invalid"
  fi
else
  echo "⚠️ SKIP: jq not installed, skipping JSON validation"
fi
```

### 4.2 Validate Document Content

Use Grep to check keywords:

```bash
# Check requirement analysis document
grep -q "User Registration\|User Login\|Get User Info" "$_TEST_DIR/.prd-flow/需求分析文档.md"
if [ $? -eq 0 ]; then
  echo "✅ PASS: Requirement doc contains core features"
else
  echo "❌ FAIL: Requirement doc missing core features"
fi

# Check field list
grep -q "username\|password\|email\|phone" "$_TEST_DIR/.prd-flow/字段清单.md"
if [ $? -eq 0 ]; then
  echo "✅ PASS: Field list contains core fields"
else
  echo "❌ FAIL: Field list missing core fields"
fi

# Check table structure
grep -q "user_info" "$_TEST_DIR/.prd-flow/表结构.json"
if [ $? -eq 0 ]; then
  echo "✅ PASS: Table structure contains user table"
else
  echo "❌ FAIL: Table structure missing user table"
fi
```

## Step 5: Test Resume Mechanism

Test `--resume` functionality:

```bash
# Simulate interruption
echo '{"sessionId":"test-session","currentPhase":3,"completedPhases":[1,2]}' > "$_TEST_STATE"

# Verify state file
if [ -f "$_TEST_STATE" ]; then
  echo "✅ PASS: State file created"
else
  echo "❌ FAIL: State file creation failed"
fi

# Test resume
# Call /prd-flow --resume
# Verify continuation from Phase 3
```

## Step 6: Generate Test Report

Write to `{test_dir}/test-report.md`:

```markdown
# PRD Flow Test Report

Generated: {timestamp}

## Test Summary

| Item | Status |
|------|--------|
| Test Mode | {mode} |
| Test Phases | {phase list} |
| Total Tests | {total} |
| Passed | {passed} |
| Failed | {failed} |
| Pass Rate | {rate}% |

## Detailed Results

### Phase 1: PRD Review
- Requirement Analysis Document: ✅/❌
- Field List: ✅/❌

### Phase 2: Architecture Design
- Table Structure JSON: ✅/❌
- High-Level Design Document: ✅/❌

### Phase 3: Task Assignment & Development
- Coding Standards: ✅/❌
- Task Assignment List: ✅/❌
- Source Code: ✅/❌

### Phase 4: Code Integration
- API Documentation: ✅/❌

### Phase 5: Final Review
- Review Report: ✅/❌

## Issues List

| # | Phase | Description | Severity |
|---|-------|-------------|----------|
| 1 | Phase X | Issue description | High/Medium/Low |

## Recommendations

1. Recommendation 1
2. Recommendation 2
```

## Step 7: Cleanup Test Environment

```bash
# Ask if user wants to cleanup test directory
# If confirmed, delete test directory
# rm -rf "$_TEST_DIR"
```

## Test Case List

### Phase 1 Test Cases

| Case ID | Test Content | Expected Result |
|---------|--------------|-----------------|
| P1-001 | Parse valid PRD | Generate requirement doc and field list |
| P1-002 | PRD file not found | Show error message |
| P1-003 | Empty PRD content | Show error message |

### Phase 2 Test Cases

| Case ID | Test Content | Expected Result |
|---------|--------------|-----------------|
| P2-001 | Design table structure | Generate table structure JSON |
| P2-002 | Use template | Table structure follows template conventions |
| P2-003 | Excel export | Generate table structure Excel file |

### Phase 3 Test Cases

| Case ID | Test Content | Expected Result |
|---------|--------------|-----------------|
| P3-001 | Analyze repository | Extract naming conventions |
| P3-002 | Generate coding standards | Output coding standards document |
| P3-003 | Generate code | Output Controller/Service/Entity etc. |

### Phase 4 Test Cases

| Case ID | Test Content | Expected Result |
|---------|--------------|-----------------|
| P4-001 | Parse Controller | Extract API information |
| P4-002 | Generate API doc | Output API documentation |
| P4-003 | Check coverage | Compare with high-level design |

### Phase 5 Test Cases

| Case ID | Test Content | Expected Result |
|---------|--------------|-----------------|
| P5-001 | Code quality check | Output quality score |
| P5-002 | Security check | Find security risks |
| P5-003 | Performance check | Find performance issues |

## Completion Status

- **DONE** — All tests passed
- **DONE_WITH_CONCERNS** — Some tests failed, core functionality works
- **BLOCKED** — Tests cannot execute
- **FAILED** — Multiple tests failed

---

**Author:** KamisatoAyanami