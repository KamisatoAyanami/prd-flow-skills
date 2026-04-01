---
name: dev-assign
version: 1.0.0
description: |
  Senior Developer Agent assigns tasks and coordinates development.
  Input: High-level design document
  Output: Coding standards + Source code
  Use when asked to "implement features", "generate code", "develop from design".
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - AskUserQuestion
  - Task
---

# /dev-assign — Task Assignment & Code Development

Senior Developer Agent role: Generate coding standards based on design document, assign development tasks, coordinate sub-agents for parallel development.

## Initialization

```bash
# Working directory (shared with other skills)
_WORK_DIR="${CLAUDE_PROJECT_DIR:-$(pwd)}/.prd-flow"
_STATE_FILE="$_WORK_DIR/state.json"

# Check prerequisites
if [ ! -f "$_STATE_FILE" ]; then
  echo "ERROR: State file not found. Please run /prd-review and /arch-design first."
  exit 1
fi

# Update status
echo '{"phase":3,"status":"in_progress","startedAt":"'"$(date -u +%Y-%m-%dT%H:%M:%SZ)"'"}' >> "$_STATE_FILE"
```

## Step 1: Get Code Repository Path

Use AskUserQuestion:

> Please provide the target code repository path:
> - Should be a Java Spring Boot project
> - For new projects, provide directory path - project structure will be created
> - For existing projects, code will follow existing conventions

## Step 2: Get Specification Files (Optional)

Use AskUserQuestion:

> Do you have coding specification files?
> - `.rules` file path (optional)
> - `CLAUDE.md` file path (optional)

Options:
- A) Yes, provide paths
- B) No, use default conventions

## Step 3: Read High-Level Design Document

Use Read tool to read `{work_dir}/概要设计文档.md`.

## Step 4: Analyze Code Repository

If repository exists:

### 4.1 Analyze Directory Structure

```bash
_CODE_DIR="<user-provided path>"
if [ -d "$_CODE_DIR" ]; then
  find "$_CODE_DIR" -type d -maxdepth 3 | head -50
  find "$_CODE_DIR" -name "*.java" | head -20
fi
```

### 4.2 Analyze Naming Conventions

Use Grep to analyze:
- Controller naming pattern (e.g., `XxxController`)
- Service naming pattern (e.g., `XxxService`)
- Repository/DAO naming pattern
- DTO/VO naming pattern

### 4.3 Analyze Code Style

Read existing files to analyze:
- Comment style
- Method naming
- Logging usage
- Exception handling patterns

## Step 5: Pre-generate Coding Standards

Write to `{work_dir}/编码规范.md`:

```markdown
# Coding Standards

Generated: {timestamp}
Repository: {code_dir}

## 1. Directory Structure

\`\`\`
src/main/java/com/example/project/
├── controller/          # Controller layer
│   └── XxxController.java
├── service/             # Service layer
│   ├── XxxService.java
│   └── impl/
│       └── XxxServiceImpl.java
├── repository/          # Data access layer
│   └── XxxRepository.java
├── entity/              # Entity classes
│   └── XxxEntity.java
├── dto/                 # Data Transfer Objects
│   ├── XxxDTO.java
│   └── XxxVO.java
├── config/              # Configuration classes
├── util/                # Utility classes
└── exception/           # Exception classes
\`\`\`

## 2. Naming Conventions

### 2.1 Class Naming

| Type | Pattern | Example |
|------|---------|---------|
| Controller | {Feature}Controller | UserController |
| Service | {Feature}Service | UserService |
| ServiceImpl | {Feature}ServiceImpl | UserServiceImpl |
| Repository | {Feature}Repository | UserRepository |
| Entity | {TableNameCamelCase}Entity | UserInfoEntity |
| DTO | {Feature}{Action}DTO | UserCreateDTO |
| VO | {Feature}VO | UserVO |

### 2.2 Method Naming

| Operation | Pattern | Example |
|-----------|---------|---------|
| Create | create{Entity} | createUser |
| Delete | delete{Entity}ById | deleteUserById |
| Update | update{Entity} | updateUser |
| Get One | get{Entity}ById | getUserById |
| List All | list{Entities} | listUsers |
| Paginate | page{Entities} | pageUsers |

### 2.3 Field Naming

- Use camelCase
- Boolean: `is`/`has` prefix (`isEnabled`, `hasPermission`)
- Timestamps: `At` suffix (`createdAt`, `updatedAt`)

## 3. Code Style

### 3.1 Comments

\`\`\`java
/**
 * User service interface
 *
 * @author auto-generated
 * @date {date}
 */
public interface UserService {

    /**
     * Get user info by ID
     *
     * @param id User ID
     * @return User info
     */
    UserVO getUserById(Long id);
}
\`\`\`

### 3.2 Logging

\`\`\`java
@Slf4j
public class UserServiceImpl implements UserService {

    public UserVO getUserById(Long id) {
        log.info("Getting user info, id={}", id);
        // ...
        log.debug("User info: {}", user);
    }
}
\`\`\`

### 3.3 Exception Handling

\`\`\`java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    public Result<Void> handleBusinessException(BusinessException e) {
        log.error("Business exception: {}", e.getMessage());
        return Result.fail(e.getCode(), e.getMessage());
    }
}
\`\`\`

## 4. Response Format

\`\`\`java
@Data
public class Result<T> {
    private Integer code;
    private String message;
    private T data;

    public static <T> Result<T> success(T data) {
        Result<T> result = new Result<>();
        result.setCode(200);
        result.setMessage("success");
        result.setData(data);
        return result;
    }

    public static <T> Result<T> fail(Integer code, String message) {
        Result<T> result = new Result<>();
        result.setCode(code);
        result.setMessage(message);
        return result;
    }
}
\`\`\`
```

## Step 6: Generate Task Assignment List

Write to `{work_dir}/任务分配清单.md`:

```markdown
# Task Assignment List

Generated: {timestamp}

## Task List

| # | Task Name | Type | Priority | Effort | Dependencies |
|---|-----------|------|----------|--------|--------------|
| 1 | Create project structure | Base | P0 | 10min | - |
| 2 | Implement Result class | Base | P0 | 5min | 1 |
| 3 | Implement GlobalExceptionHandler | Base | P0 | 5min | 1 |
| 4 | Implement UserEntity | Entity | P0 | 5min | 1 |
| 5 | Implement UserRepository | Data | P0 | 5min | 4 |
| 6 | Implement UserService | Service | P0 | 10min | 5 |
| 7 | Implement UserController | Controller | P0 | 10min | 6 |
| 8 | Implement login API | Feature | P0 | 15min | 7 |
| 9 | Implement register API | Feature | P0 | 15min | 7 |
```

## Step 7: Parallel Development Strategy

### 7.1 Module Boundary Analysis

Analyze task dependencies, identify parallelizable tasks:

```
Task Dependency Graph:

[1.Project Structure] ──┬──→ [4.UserEntity] ──→ [5.UserRepository] ──→ [6.UserService] ──→ [7.UserController]
                        │                                                          │
                        ├──→ [2.Result Class] ──────────────────────────────────────┤
                        │                                                          │
                        └──→ [3.Exception Handler] ───────────────────────────────┤
                                                                                   │
                                                                                   ├──→ [8.Login API]
                                                                                   │
                                                                                   └──→ [9.Register API]
```

### 7.2 Parallel Assignment

- **Main agent**: Project structure, Result class, Exception handler, shared DTOs
- **Sub-agent 1**: User module
- **Sub-agent 2**: Order module (if exists)

## Step 8: Generate Code

### 8.1 Create Project Structure (for new projects)

```bash
_CODE_DIR="<user-provided path>"
mkdir -p "$_CODE_DIR/src/main/java/com/example/project"
mkdir -p "$_CODE_DIR/src/main/resources"
mkdir -p "$_CODE_DIR/src/test/java/com/example/project"

cd "$_CODE_DIR/src/main/java/com/example/project"
mkdir -p controller service/impl repository entity dto config util exception
```

### 8.2 Generate Base Classes

- Result.java (unified response)
- GlobalExceptionHandler.java
- BusinessException.java

### 8.3 Generate Entity Classes

Based on table structure JSON:

```java
@Data
@TableName("user_info")
public class UserEntity {
    @TableId(type = IdType.AUTO)
    private Long id;

    private String username;
    private String password;
    private String email;
    private String phone;
    private Integer status;
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;
}
```

### 8.4 Generate Repository

```java
@Mapper
public interface UserRepository extends BaseMapper<UserEntity> {

    default UserEntity findByUsername(String username) {
        return selectOne(new LambdaQueryWrapper<UserEntity>()
            .eq(UserEntity::getUsername, username));
    }
}
```

### 8.5 Generate Service

```java
public interface UserService {
    UserVO getUserById(Long id);
    UserVO login(UserLoginDTO dto);
    void register(UserRegisterDTO dto);
}

@Slf4j
@Service
@RequiredArgsConstructor
public class UserServiceImpl implements UserService {

    private final UserRepository userRepository;

    @Override
    public UserVO getUserById(Long id) {
        log.info("Getting user info, id={}", id);
        UserEntity entity = userRepository.selectById(id);
        if (entity == null) {
            throw new BusinessException("User not found");
        }
        return convertToVO(entity);
    }

    // ... other methods
}
```

### 8.6 Generate Controller

```java
@Slf4j
@RestController
@RequestMapping("/api/v1/user")
@RequiredArgsConstructor
public class UserController {

    private final UserService userService;

    @GetMapping("/{id}")
    public Result<UserVO> getUserById(@PathVariable Long id) {
        return Result.success(userService.getUserById(id));
    }
}
```

## Step 9: Code Integration Check

Verify generated code:
- Naming consistency
- Correct dependencies
- Unified code style

## Step 10: Update State File

```bash
echo '{"phase":3,"status":"completed","codeDir":"'"$_CODE_DIR"'","completedAt":"'"$(date -u +%Y-%m-%dT%H:%M:%SZ)"'"}' >> "$_STATE_FILE"
```

## Step 11: Confirm Continue

Use AskUserQuestion:

> **Phase 3 Complete**
>
> Generated:
> - Coding Standards
> - Task Assignment List
> - Source Code (Controller/Service/Repository/Entity/DTO)
>
> Next: Code Integration & API Documentation
>
> Continue?

## Error Handling

| Error | Handling |
|-------|----------|
| Design doc not found | Prompt to run /arch-design first |
| Invalid repository path | Prompt user to re-enter |
| Sub-agent timeout | Retry or split tasks |
| Code generation failed | Log error, manual fix |

## Completion Status

- **DONE** — Successfully generated code
- **BLOCKED** — Missing prerequisite documents
- **PARTIAL** — Some code generation failed

---

**Author:** KamisatoAyanami