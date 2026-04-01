---
name: final-review
version: 1.0.0
description: |
  Architecture Agent performs final code review.
  Input: All documents and code
  Output: Review Report
  Use when asked to "review code", "final review", "code quality check".
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
  - Write
  - AskUserQuestion
---

# /final-review — Final Code Review

Architecture Agent role: Comprehensive review of completed code and documentation, output quality assessment report.

## Initialization

```bash
# Working directory
_WORK_DIR="${CLAUDE_PROJECT_DIR:-$(pwd)}/.prd-flow"
_STATE_FILE="$_WORK_DIR/state.json"

# Update status
echo '{"phase":5,"status":"in_progress","startedAt":"'"$(date -u +%Y-%m-%dT%H:%M:%SZ)"'"}' >> "$_STATE_FILE"
```

## Step 1: Read All Documents

Read all documents from working directory:
- Requirement Analysis Document
- Field List
- Table Structure JSON
- High-Level Design Document
- Coding Standards
- API Documentation

## Step 2: Read All Code

Scan code directory, read all key files:
- Controller classes
- Service classes
- Repository classes
- Entity classes
- DTO/VO classes
- Configuration classes

## Step 3: Code Quality Checks

### 3.1 Naming Convention Check

Verify coding standards compliance:
- Class naming: `{Feature}Controller/Service/Repository` pattern
- Method naming: `create/get/update/delete` pattern
- Variable naming: camelCase

### 3.2 Code Structure Check

- Circular dependencies
- Overly complex classes (too many fields/methods)
- Duplicate code

### 3.3 Security Check

| Check Item | Risk Level | Description |
|------------|------------|-------------|
| SQL Injection | High | Parameterized queries used? |
| XSS Attack | Medium | Output escaped? |
| Password Storage | High | Encrypted storage? |
| Sensitive Info Exposure | Medium | Logs contain sensitive data? |
| Authentication | High | Protected endpoints secured? |

### 3.4 Performance Check

- N+1 query issues
- Missing indexes
- Unnecessary loop queries

### 3.5 Exception Handling Check

- Uncaught exceptions
- Reasonable exception handling
- Clear error messages

## Step 4: Document Consistency Check

Compare documents with code:

| Check Item | Status |
|------------|--------|
| API count matches design doc | ✅/❌ |
| Fields match table structure | ✅/❌ |
| Features match requirements | ✅/❌ |

## Step 5: Generate Review Report

Write to `{work_dir}/Review报告.md`:

```markdown
# Review Report

Generated: {timestamp}
Repository: {code_dir}

---

## 1. Overall Assessment

### 1.1 Quality Score

| Dimension | Score (0-10) | Notes |
|-----------|--------------|-------|
| Code Standards | 8 | Good naming, minor inconsistencies |
| Feature Completeness | 9 | All features implemented |
| Security | 7 | Basic measures, need password complexity |
| Performance | 8 | No obvious issues, recommend caching |
| Maintainability | 8 | Clear structure, good comments |
| **Total** | **8.0** | **Good** |

### 1.2 Requirements Satisfaction

| Module | Design Doc | Implementation | Coverage |
|--------|------------|----------------|----------|
| User Login | ✅ | ✅ | 100% |
| User Register | ✅ | ✅ | 100% |
| Get User Info | ✅ | ✅ | 100% |

**Overall Coverage: 100%**

---

## 2. Standards Compliance

### 2.1 Naming Conventions

| Type | Expected | Actual | Status |
|------|----------|--------|--------|
| Controller | XxxController | UserController | ✅ |
| Service | XxxService | UserService | ✅ |
| Repository | XxxRepository | UserRepository | ✅ |
| Entity | XxxEntity | UserEntity | ✅ |

### 2.2 Code Style

- ✅ Complete comments
- ✅ Standard logging
- ✅ Unified exception handling
- ⚠️ Some methods too long (>50 lines)

---

## 3. Security Check

### 3.1 Security Checklist

| Check Item | Status | Notes |
|------------|--------|-------|
| SQL Injection Protection | ✅ | Parameterized queries |
| XSS Protection | ✅ | Output escaped |
| Password Encryption | ✅ | BCrypt used |
| Sensitive Logs | ⚠️ | Some logs contain user info |
| API Authentication | ✅ | JWT Token |
| Parameter Validation | ✅ | @Valid annotation |

### 3.2 Security Recommendations

1. **Password Complexity**: Add complexity validation requiring letters, numbers, special chars
2. **Login Attempt Limits**: Add failure count limits to prevent brute force
3. **Sensitive Log Masking**: Mask sensitive info in logs

---

## 4. Performance Analysis

### 4.1 Potential Performance Issues

| Location | Issue | Severity | Recommendation |
|----------|-------|----------|----------------|
| UserService#listUsers | No pagination, may return large data | Medium | Add pagination params |
| - | No caching | Low | Consider Redis cache |

### 4.2 Database Indexes

| Table | Recommended Index | Created |
|-------|-------------------|---------|
| user_info | idx_username | ✅ |
| user_info | idx_phone | ✅ |

---

## 5. Issues List

### 5.1 High Priority

| # | Issue | Location | Recommendation |
|---|-------|----------|----------------|
| 1 | Missing login attempt limits | UserService#login | Add failure counter |

### 5.2 Medium Priority

| # | Issue | Location | Recommendation |
|---|-------|----------|----------------|
| 2 | List query without pagination | UserService#listUsers | Add pagination |
| 3 | Logs contain sensitive info | UserController | Mask data |

### 5.3 Low Priority

| # | Issue | Location | Recommendation |
|---|-------|----------|----------------|
| 4 | Some methods too long | UserServiceImpl | Consider splitting |

---

## 6. Improvement Recommendations

### 6.1 Architecture Improvements

1. **Add Cache Layer**: Consider Redis for hot data
2. **Add Message Queue**: For async tasks
3. **Add Distributed Lock**: For concurrent scenarios

### 6.2 Code Improvements

1. **Add Unit Tests**: Current coverage is 0
2. **Add Integration Tests**: API integration tests
3. **Code Comments**: More detailed comments for complex logic

### 6.3 Operations Improvements

1. **Health Check Endpoint**: `/actuator/health`
2. **Monitoring**: Prometheus/Grafana integration
3. **Tracing**: SkyWalking/Zipkin integration

---

## 7. Review Conclusion

### 7.1 Strengths

1. ✅ Clear code structure, well-layered
2. ✅ Consistent naming conventions
3. ✅ Complete exception handling
4. ✅ Standard logging
5. ✅ Security measures in place

### 7.2 Areas for Improvement

1. ⚠️ Missing login attempt limits
2. ⚠️ List queries lack pagination
3. ⚠️ Missing unit tests
4. ⚠️ Logs need masking

### 7.3 Final Conclusion

**Code Quality: Good (8.0/10)**

Overall quality is good, meets requirement specifications. Recommend addressing high-priority issues before deployment.

---

## 8. Sign-off

| Role | Date | Signature |
|------|------|-----------|
| Architect | {date} | AI Generated |
```

## Step 6: Update State File

```bash
echo '{"phase":5,"status":"completed","outputs":{"reviewReport":"Review报告.md"},"completedAt":"'"$(date -u +%Y-%m-%dT%H:%M:%SZ)"'"}' >> "$_STATE_FILE"
```

## Step 7: Output Completion Report

Use AskUserQuestion:

> **🎉 Pipeline Complete!**
>
> Generated Documents:
> - ✅ Requirement Analysis Document
> - ✅ Field List
> - ✅ Table Structure JSON
> - ✅ High-Level Design Document
> - ✅ Coding Standards
> - ✅ API Documentation
> - ✅ Review Report
>
> Code Quality Score: **8.0/10** (Good)
>
> See Review Report for detailed assessment.

## Completion Status

- **DONE** — Review complete, code quality good
- **DONE_WITH_CONCERNS** — Review complete, issues need attention
- **BLOCKED** — Cannot complete review

---

**Author:** KamisatoAyanami