# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-04-01

### Added
- Initial release of PRD Flow Skills
- **Phase 1 - PRD Review**: Parse PRD documents, extract requirements and field lists
- **Phase 2 - Architecture Design**: Design database schema and generate high-level design documents
- **Phase 3 - Development**: Generate coding standards and source code
- **Phase 4 - Code Integration**: Generate API documentation from source code
- **Phase 5 - Final Review**: Code quality and security review
- State management with JSON persistence
- Resume mechanism for interrupted pipelines
- Support for `--resume` and `--phase N` command line arguments
- Automated testing skill `/test-prd-flow`
- Bilingual documentation (English/Chinese)

### Features
- Multi-agent parallel development support
- Pre-generated coding standards for consistency
- Table structure export to Excel (optional)
- Template support for database naming conventions
- Comprehensive error handling

### Tech Stack
- Java Spring Boot
- MySQL / PostgreSQL
- MyBatis-Plus
- JWT Authentication
- BCrypt Password Encryption