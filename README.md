# PRD Flow Skills

[English](#english) | [中文](#中文)

---

<a name="english"></a>
## English

**From PRD to Code - A Complete Development Pipeline**

A comprehensive Claude Code skills package that automates the entire development workflow from PRD (Product Requirements Document) review to final code review.

### Features

- **5-Phase Pipeline**: PRD Review → Architecture Design → Development → Code Integration → Final Review
- **Resume Support**: Interrupt at any phase and resume later
- **State Management**: JSON-based state persistence across phases
- **Multi-Agent Development**: Parallel code generation with consistent coding standards
- **Automated Documentation**: Generates requirement docs, API docs, and review reports

### Quick Start

```bash
/prd-flow              # Start a new pipeline
/prd-flow --resume     # Resume from last checkpoint
/prd-flow --phase 3    # Start from specific phase
```

### Pipeline Overview

```
PRD Document
    │
    ▼
/prd-review ──────→ Requirement Doc + Field List
    │
    ▼
/arch-design ─────→ Table Structure + Design Doc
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

### Included Skills

| Skill | Phase | Description |
|-------|-------|-------------|
| `/prd-review` | 1 | Review PRD, extract requirements and fields |
| `/arch-design` | 2 | Design database schema and architecture |
| `/dev-assign` | 3 | Generate coding standards and source code |
| `/code-integrate` | 4 | Generate API documentation |
| `/final-review` | 5 | Code quality and security review |
| `/test-prd-flow` | - | Automated testing |

### Tech Stack

- **Backend**: Java Spring Boot
- **Database**: MySQL / PostgreSQL
- **ORM**: MyBatis-Plus
- **Auth**: JWT
- **Encryption**: BCrypt

### Installation

```bash
# Clone or copy to Claude Code skills directory
git clone https://github.com/KamisatoAyanami/prd-flow-skills.git
cp -r prd-flow-skills ~/.claude/skills/
```

### Generated Artifacts

| Document | Phase | Description |
|----------|-------|-------------|
| `需求分析文档.md` | 1 | Requirements analysis |
| `字段清单.md` | 1 | Field list per module |
| `表结构.json` | 2 | Database schema (JSON) |
| `概要设计文档.md` | 2 | High-level design doc |
| `编码规范.md` | 3 | Coding standards |
| `任务分配清单.md` | 3 | Task assignment list |
| `接口详细设计文档.md` | 4 | API documentation |
| `Review报告.md` | 5 | Quality review report |

---

<a name="中文"></a>
## 中文

**从 PRD 到代码 - 完整开发流水线**

一套完整的 Claude Code skills 包，自动化从 PRD（产品需求文档）评审到最终代码 Review 的整个开发流程。

### 功能特点

- **5 阶段流水线**：PRD 评审 → 架构设计 → 开发 → 代码梳理 → 最终 Review
- **中断恢复**：任意阶段中断后可恢复
- **状态管理**：基于 JSON 的阶段状态持久化
- **多 Agent 并行开发**：并行代码生成，保持编码规范一致
- **自动化文档**：自动生成需求文档、API 文档、Review 报告

### 快速开始

```bash
/prd-flow              # 开始新流程
/prd-flow --resume     # 从上次中断处恢复
/prd-flow --phase 3    # 从指定阶段开始
```

### 流程概览

```
PRD 文档
    │
    ▼
/prd-review ──────→ 需求分析文档 + 字段清单
    │
    ▼
/arch-design ─────→ 表结构 + 概要设计文档
    │
    ▼
/dev-assign ──────→ 编码规范 + 源代码
    │
    ▼
/code-integrate ──→ 接口详细设计文档
    │
    ▼
/final-review ────→ 质量报告
```

### 安装

```bash
# 克隆或复制到 Claude Code skills 目录
git clone https://github.com/KamisatoAyanami/prd-flow-skills.git
cp -r prd-flow-skills ~/.claude/skills/
```

### 生成的文档

| 文档 | 阶段 | 说明 |
|------|------|------|
| `需求分析文档.md` | 1 | 功能模块、业务流程、逻辑评估 |
| `字段清单.md` | 1 | 每个模块涉及的字段列表 |
| `表结构.json` | 2 | 数据库表结构定义 |
| `概要设计文档.md` | 2 | 功能接口、技术选型 |
| `编码规范.md` | 3 | 命名规范、代码风格 |
| `任务分配清单.md` | 3 | 开发任务分配 |
| `接口详细设计文档.md` | 4 | 完整接口文档 |
| `Review报告.md` | 5 | 代码质量评分、问题列表 |

---

## Author

**KamisatoAyanami**

## License

MIT License