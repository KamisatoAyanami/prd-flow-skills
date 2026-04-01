---
name: arch-design
version: 1.0.0
description: |
  Architecture Agent designs database schema and high-level architecture.
  Input: Field List from Phase 1
  Output: Table Structure JSON + Design Document
  Use when asked to "design database", "create table structure", "generate architecture".
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - AskUserQuestion
---

# /arch-design — Architecture Design & Table Structure Generation

Architecture Agent role: Design database schema based on field list, generate high-level design document.

## Initialization

```bash
# Working directory (shared with prd-review)
_WORK_DIR="${CLAUDE_PROJECT_DIR:-$(pwd)}/.prd-flow"
_STATE_FILE="$_WORK_DIR/state.json"

# Check prerequisites
if [ ! -f "$_STATE_FILE" ]; then
  echo "ERROR: State file not found. Please run /prd-review first."
  exit 1
fi

# Update status
echo '{"phase":2,"status":"in_progress","startedAt":"'"$(date -u +%Y-%m-%dT%H:%M:%SZ)"'"}' >> "$_STATE_FILE"
```

## Step 1: Read Field List

Use Read tool to read `{work_dir}/字段清单.md`.

If file not found, prompt user to run `/prd-review` first.

## Step 2: Ask Database Type

Use AskUserQuestion:

> Please select your database type:

Options:
- A) MySQL (default)
- B) PostgreSQL
- C) Oracle
- D) SQL Server

Default selection: MySQL.

## Step 3: Ask for Table Structure Template (Optional)

Use AskUserQuestion:

> Do you have a table structure template?
> - If yes, provide the template file path (JSON format)
> - Template will be used as naming convention reference

Options:
- A) Yes, provide template path
- B) No template, use default conventions

## Step 4: Design Table Structure

As Architecture Agent, design table structure based on field list:

### 4.1 Table Naming Convention

- Use snake_case for table names
- Meaningful names, e.g., `user_info`, `order_detail`
- Junction tables: `{tableA}_{tableB}_rel`

### 4.2 Field Naming Convention

- Primary key: `id` (BIGINT)
- Foreign key: `{referenced_table}_id`
- Timestamps: `created_at`, `updated_at`, `deleted_at`
- Status: `status` (TINYINT/SMALLINT)
- Amount: `DECIMAL(18,2)`

### 4.3 Common Fields

Every table should include:
- `id` — Primary key, auto-increment or snowflake ID
- `created_at` — Creation timestamp
- `updated_at` — Update timestamp
- `created_by` — Creator (optional)
- `updated_by` — Updater (optional)
- `deleted_at` — Soft delete marker (optional)

### 4.4 Index Design

- Primary key auto-indexed
- Foreign keys indexed
- Frequently queried fields indexed
- Composite indexes based on query patterns

## Step 5: Generate Table Structure JSON

Write to `{work_dir}/表结构.json`:

```json
{
  "database": "mysql",
  "version": "1.0.0",
  "tables": [
    {
      "name": "user_info",
      "comment": "User information table",
      "engine": "InnoDB",
      "charset": "utf8mb4",
      "fields": [
        {
          "name": "id",
          "type": "BIGINT",
          "nullable": false,
          "primaryKey": true,
          "autoIncrement": true,
          "comment": "Primary key"
        },
        {
          "name": "username",
          "type": "VARCHAR(50)",
          "nullable": false,
          "comment": "Username",
          "index": true
        },
        {
          "name": "password",
          "type": "VARCHAR(100)",
          "nullable": false,
          "comment": "Password (encrypted)"
        },
        {
          "name": "email",
          "type": "VARCHAR(100)",
          "nullable": true,
          "comment": "Email address"
        },
        {
          "name": "phone",
          "type": "VARCHAR(20)",
          "nullable": true,
          "comment": "Phone number"
        },
        {
          "name": "status",
          "type": "TINYINT",
          "nullable": false,
          "defaultValue": "1",
          "comment": "Status: 0-disabled, 1-enabled"
        },
        {
          "name": "created_at",
          "type": "DATETIME",
          "nullable": false,
          "defaultValue": "CURRENT_TIMESTAMP",
          "comment": "Creation time"
        },
        {
          "name": "updated_at",
          "type": "DATETIME",
          "nullable": false,
          "defaultValue": "CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP",
          "comment": "Update time"
        }
      ],
      "indexes": [
        {
          "name": "idx_username",
          "fields": ["username"],
          "unique": true
        },
        {
          "name": "idx_phone",
          "fields": ["phone"]
        }
      ]
    }
  ]
}
```

## Step 6: Ask for Excel Export (Optional)

Use AskUserQuestion:

> Export table structure to Excel?
> - Requires Python environment (openpyxl)

Options:
- A) Yes, export to Excel
- B) No, JSON only

If A, attempt Python export (similar to Chinese version).

## Step 7: Generate High-Level Design Document

Write to `{work_dir}/概要设计文档.md`:

```markdown
# High-Level Design Document

Generated: {timestamp}
Database Type: {database_type}

## 1. System Architecture

### 1.1 Technology Stack

| Layer | Technology | Notes |
|-------|------------|-------|
| Frontend | Vue.js / React | User interface |
| Backend | Java Spring Boot | Business logic |
| Database | MySQL 8.0 | Data storage |
| Cache | Redis | Session cache |

### 1.2 System Layers

```
┌─────────────────────────────────────┐
│           Controller Layer          │
│     (API definitions, validation)   │
├─────────────────────────────────────┤
│            Service Layer            │
│     (Business logic, transactions)  │
├─────────────────────────────────────┤
│          Repository Layer           │
│     (Data access, SQL execution)    │
├─────────────────────────────────────┤
│            Entity Layer             │
│     (Entity definitions, ORM)       │
└─────────────────────────────────────┘
```

## 2. API List

### User Module

| API Name | Endpoint | Method | Description |
|----------|----------|--------|-------------|
| User Login | /api/v1/auth/login | POST | User authentication |
| User Register | /api/v1/auth/register | POST | User registration |
| User Info | /api/v1/user/{id} | GET | Get user info |
| Update User | /api/v1/user/{id} | PUT | Update user info |

## 3. Database Design

### 3.1 ER Diagram

```
┌──────────────┐       ┌──────────────┐
│  user_info   │       │ order_info   │
├──────────────┤       ├──────────────┤
│ id (PK)      │───┐   │ id (PK)      │
│ username     │   │   │ user_id (FK) │───┐
│ password     │   │   │ total_amount │   │
│ email        │   │   │ status       │   │
│ phone        │   │   └──────────────┘   │
│ status       │   │                      │
│ created_at   │   └──────────────────────┘
│ updated_at   │
└──────────────┘
```

### 3.2 Table List

| Table | Description | Fields |
|-------|-------------|--------|
| user_info | User information | 8 |
| order_info | Order information | 6 |

## 4. API Design

### 4.1 User Login

**Endpoint:** POST /api/v1/auth/login

**Input:**
| Param | Required | Type | Description |
|-------|----------|------|-------------|
| username | Yes | String | Username |
| password | Yes | String | Password |

**Output:**
| Param | Type | Description |
|-------|------|-------------|
| token | String | JWT Token |
| userId | Long | User ID |

**Logic:**
1. Validate input format
2. Query user existence
3. Verify password
4. Generate JWT Token
5. Return result

## 5. Non-Functional Requirements

### 5.1 Performance
- API response time < 200ms
- DB query < 100ms

### 5.2 Security
- Password encryption (BCrypt)
- Sensitive APIs require authentication
- SQL injection prevention

### 5.3 Scalability
- Support horizontal scaling
- Stateless design
```

## Step 8: Update State File

```bash
_STATE=$(cat "$_STATE_FILE" 2>/dev/null || echo '{}')
echo "$_STATE" | jq '. + {"phase":2,"status":"completed","outputs":{"tableStructure":"表结构.json","designDoc":"概要设计文档.md"},"completedAt":"'"$(date -u +%Y-%m-%dT%H:%M:%SZ)"'"}' > "$_STATE_FILE"
```

## Step 9: Confirm Continue

Use AskUserQuestion:

> **Phase 2 Complete**
>
> Generated:
> - Table Structure JSON
> - Table Structure Excel (optional)
> - High-Level Design Document
>
> Next: Task Assignment & Development
>
> Continue?

Options:
- A) Continue to next phase
- B) View generated documents
- C) Modify table structure
- D) Exit (save progress)

## Error Handling

| Error | Handling |
|-------|----------|
| Field list not found | Prompt to run /prd-review first |
| Python/openpyxl not installed | Skip Excel export, JSON only |
| Write failed | Check directory permissions |

## Completion Status

- **DONE** — Successfully generated table structure and design document
- **BLOCKED** — Missing field list
- **NEEDS_CONTEXT** — Insufficient field information

---

**Author:** KamisatoAyanami