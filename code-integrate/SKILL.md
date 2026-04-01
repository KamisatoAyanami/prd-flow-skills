---
name: code-integrate
version: 1.0.0
description: |
  Code integration and API documentation generation.
  Input: Source code files
  Output: Detailed API Documentation
  Use when asked to "generate API docs", "document interfaces", "integrate code".
allowed-tools:
  - Bash
  - Read
  - Write
  - Grep
  - Glob
  - AskUserQuestion
---

# /code-integrate — Code Integration & API Documentation

Code Integration Agent role: Analyze completed code, generate detailed API documentation.

## Initialization

```bash
# Working directory
_WORK_DIR="${CLAUDE_PROJECT_DIR:-$(pwd)}/.prd-flow"
_STATE_FILE="$_WORK_DIR/state.json"

# Check prerequisites
if [ ! -f "$_STATE_FILE" ]; then
  echo "ERROR: State file not found. Please run prerequisite phases first."
  exit 1
fi

# Update status
echo '{"phase":4,"status":"in_progress","startedAt":"'"$(date -u +%Y-%m-%dT%H:%M:%SZ)"'"}' >> "$_STATE_FILE"
```

## Step 1: Determine Code Directory

Read code directory path from state file, or ask user.

## Step 2: Scan Code Files

```bash
_CODE_DIR="<code directory path>"

# Scan Controller files
find "$_CODE_DIR" -name "*Controller.java" -type f

# Scan Service files
find "$_CODE_DIR" -name "*Service.java" -type f

# Scan Entity files
find "$_CODE_DIR" -name "*Entity.java" -type f
```

## Step 3: Analyze Each Controller

For each Controller file:

### 3.1 Extract API Information

Use Grep and Read tools to analyze:
- Class-level `@RequestMapping` for base path
- Method-level `@GetMapping`, `@PostMapping`, etc. for endpoint paths
- `@RequestParam`, `@PathVariable`, `@RequestBody` for parameter info

### 3.2 Analyze Service Methods

Read corresponding Service interface and implementation:
- Method signature
- Business logic flow
- Exception handling

### 3.3 Analyze Entity and DTO

Read entity classes to extract:
- Field list
- Field types
- Field comments

## Step 4: Generate API Documentation

Write to `{work_dir}/接口详细设计文档.md`:

```markdown
# API Documentation

Generated: {timestamp}

---

## 1. User Login

### 1.1 Description

User login via username and password. Returns JWT Token on success.

### 1.2 Endpoint

\`\`\`
POST /api/v1/auth/login
\`\`\`

### 1.3 Input Parameters

| Parameter | Required | Type | Format | Description |
|-----------|----------|------|--------|-------------|
| username | Yes | String | 4-20 chars, alphanumeric + underscore | Username |
| password | Yes | String | 6-20 chars | Password |

**Request Example:**

\`\`\`json
{
  "username": "testuser",
  "password": "123456"
}
\`\`\`

### 1.4 Output Parameters

| Parameter | Type | Format | Description |
|-----------|------|--------|-------------|
| code | Integer | 200/400/401/500 | Status code |
| message | String | - | Message |
| data | Object | - | Response data |
| data.token | String | JWT format | Auth token |
| data.userId | Long | Number | User ID |
| data.username | String | - | Username |

**Success Response:**

\`\`\`json
{
  "code": 200,
  "message": "success",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "userId": 10001,
    "username": "testuser"
  }
}
\`\`\`

### 1.5 Data Sources

| Table | Purpose | Fields |
|-------|---------|--------|
| user_info | User query | id, username, password, status |

### 1.6 Processing Logic

\`\`\`
┌─────────────────────────────────────────────────────────────┐
│                      User Login Flow                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Validate parameter format                               │
│     ├─ Username: not empty, 4-20 chars                     │
│     └─ Password: not empty, 6-20 chars                     │
│                                                             │
│  2. Query user                                              │
│     └─ SELECT * FROM user_info WHERE username = ?          │
│                                                             │
│  3. Check user existence                                    │
│     ├─ Not found → Return 401 "Invalid credentials"        │
│     └─ Found → Continue                                    │
│                                                             │
│  4. Check user status                                       │
│     ├─ status = 0 → Return 401 "Account disabled"          │
│     └─ status = 1 → Continue                               │
│                                                             │
│  5. Verify password                                         │
│     ├─ BCrypt verification                                 │
│     ├─ No match → Return 401 "Invalid credentials"         │
│     └─ Match → Continue                                    │
│                                                             │
│  6. Generate JWT Token                                      │
│     ├─ payload: userId, username                           │
│     └─ Expiry: 24 hours                                    │
│                                                             │
│  7. Return login info                                       │
│     └─ token, userId, username                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
\`\`\`

### 1.7 Exception Handling

| # | Status Code | Description | Handling |
|---|-------------|-------------|----------|
| 1 | 400 | Invalid parameter format | Return error message |
| 2 | 401 | Invalid credentials | Return generic error |
| 3 | 401 | Account disabled | Return disabled message |
| 4 | 500 | Internal error | Log error, return generic message |

### 1.8 Potential Risks

1. **Brute force risk**: Recommend adding login attempt limits
2. **Token security**: Recommend using HTTPS

---

## 2. User Registration

### 2.1 Description

User registration for new accounts.

### 2.2 Endpoint

\`\`\`
POST /api/v1/auth/register
\`\`\`

### 2.3 Input Parameters

| Parameter | Required | Type | Format | Description |
|-----------|----------|------|--------|-------------|
| username | Yes | String | 4-20 chars, alphanumeric + underscore | Username |
| password | Yes | String | 6-20 chars | Password |
| email | No | String | Email format | Email address |
| phone | No | String | 11-digit phone | Phone number |

### 2.4 Output Parameters

| Parameter | Type | Format | Description |
|-----------|------|--------|-------------|
| code | Integer | 200/400/500 | Status code |
| message | String | - | Message |
| data | Object | - | Response data |
| data.userId | Long | Number | New user ID |

### 2.5 Data Sources

| Table | Purpose | Operation |
|-------|---------|-----------|
| user_info | User storage | INSERT |

### 2.6 Processing Logic

\`\`\`
┌─────────────────────────────────────────────────────────────┐
│                    User Registration Flow                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Validate parameter format                               │
│     ├─ Username: not empty, 4-20 chars, check duplicate    │
│     ├─ Password: not empty, 6-20 chars                     │
│     ├─ Email: optional, validate format                    │
│     └─ Phone: optional, validate format                    │
│                                                             │
│  2. Check username availability                            │
│     ├─ Exists → Return 400 "Username already taken"        │
│     └─ Available → Continue                                │
│                                                             │
│  3. Encrypt password                                        │
│     └─ BCrypt encryption                                   │
│                                                             │
│  4. Create user record                                      │
│     ├─ INSERT INTO user_info (...)                         │
│     └─ Set default status to enabled                       │
│                                                             │
│  5. Return new user ID                                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
\`\`\`

### 2.7 Exception Handling

| # | Status Code | Description | Handling |
|---|-------------|-------------|----------|
| 1 | 400 | Invalid parameter format | Return specific field errors |
| 2 | 400 | Username exists | Return duplicate message |
| 3 | 500 | Internal error | Log error, return generic message |

### 2.8 Potential Risks

1. **Batch registration**: Recommend adding captcha or IP rate limits
2. **Weak passwords**: Recommend adding password complexity validation

---

## Appendix A: Status Codes

| Code | Description |
|------|-------------|
| 200 | Success |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

## Appendix B: Database Tables

| Table | Description | Fields |
|-------|-------------|--------|
| user_info | User information | 8 |

## Appendix C: API Summary

| # | API Name | Method | Path | Auth Required |
|---|----------|--------|------|---------------|
| 1 | User Login | POST | /api/v1/auth/login | No |
| 2 | User Register | POST | /api/v1/auth/register | No |
| 3 | Get User Info | GET | /api/v1/user/{id} | Yes |
```

## Step 5: Compare with High-Level Design

Read high-level design document, compare API list:

| Design API | Implementation Status | Coverage |
|------------|----------------------|----------|
| User Login | Implemented | 100% |
| User Register | Implemented | 100% |
| Get User Info | Implemented | 100% |

If coverage < 100%, mark missing items.

## Step 6: Update State File

```bash
echo '{"phase":4,"status":"completed","outputs":{"apiDoc":"接口详细设计文档.md"},"completedAt":"'"$(date -u +%Y-%m-%dT%H:%M:%SZ)"'"}' >> "$_STATE_FILE"
```

## Step 7: Confirm Continue

Use AskUserQuestion:

> **Phase 4 Complete**
>
> Generated:
> - API Documentation
>
> Next: Final Review
>
> Continue?

## Error Handling

| Error | Handling |
|-------|----------|
| Code directory not found | Prompt user for correct path |
| No Controller files | Code structure may be incorrect |
| Parse failed | Manually supplement API docs |

## Completion Status

- **DONE** — Successfully generated API documentation
- **BLOCKED** — Missing code files
- **PARTIAL** — Some APIs could not be parsed

---

**Author:** KamisatoAyanami