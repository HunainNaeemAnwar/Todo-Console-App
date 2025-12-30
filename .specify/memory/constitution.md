<!-- SYNC IMPACT REPORT:
Version change: 1.0.1 → 1.0.2
Modified principles: Additional Constraints section updated to allow proper folder structure instead of single file
Added sections: None
Removed sections: None
Templates requiring updates: ⚠ pending /home/hunain/DO/it/.specify/templates/plan-template.md, ⚠ pending /home/hunain/DO/it/.specify/templates/spec-template.md, ⚠ pending /home/hunain/DO/it/.specify/templates/tasks-template.md
Follow-up TODOs: Update templates to reflect new constitution principles
-->
# Todo In-Memory Python Console App Constitution

## Core Principles

### Memory-Based Storage
The application must store all tasks in memory only, without any persistent storage mechanism. No file I/O, database connections, or external storage services are allowed. The data will be lost when the application terminates. This ensures simplicity and avoids complexity of data persistence for Phase 1.

**Explicit Data Storage Rules:**
- All todo tasks must be stored only in application memory for the current runtime session.
- Data storage must use an in-memory Python data structure (specifically a list of task objects).
- No form of persistence is allowed beyond the running process lifecycle.
- When the application exits or restarts, all tasks must be lost.
- File-based storage (JSON, TXT, YAML), databases (SQLite, PostgreSQL), caching systems, or any disk I/O are strictly prohibited.
- The in-memory list represents the single source of truth for task state during execution.

### CLI Interface with Argparse
The application must implement a command-line interface using Python's argparse module exclusively. The CLI must support five core commands: add, list, delete, update, and complete. All user interactions must occur through command-line arguments and standard input/output streams. This provides a consistent and familiar interface pattern for command-line applications.

### Type Hint Enforcement
All code must include comprehensive type hints following Python's typing module conventions. Variables, function parameters, return types, and class attributes must be explicitly typed. This improves code readability, enables static analysis tools, and reduces runtime errors by catching type mismatches during development.

### No External Dependencies
The application must not use any external libraries or packages beyond Python's standard library. All functionality must be implemented using built-in Python modules only. This keeps the project lightweight, eliminates dependency management complexity, and ensures compatibility across different Python environments.

### Task Model Requirements
The Task class must include exactly five required attributes: id (integer, auto-incrementing unique identifier), title (string, task name), description (string, detailed information), completed (boolean, task completion status), and created_at (datetime, timestamp of creation). These attributes form the core data model for all todo items and must be consistently maintained across all operations.

### Clean Code Standards
All code must follow clean coding practices including meaningful variable names, appropriate function decomposition, and clear separation of concerns. Functions should have single responsibilities, and code should be organized in a logical, maintainable structure. Comments should explain why something is done, not what is being done.

### Error Handling Requirements
The application must implement graceful error handling with appropriate error messages sent to stderr. All user input validation must be performed before processing, with clear error messages that help users understand what went wrong and how to correct it. The application should never crash due to invalid user input.

## Additional Constraints

The application must be implemented with a proper folder structure following clean code principles and separation of concerns. The codebase should be organized in a logical, maintainable structure with appropriate modules. Error handling must be graceful with appropriate error messages sent to stderr. The application should follow Python best practices and PEP 8 style guidelines.

## Development Workflow

Code reviews must verify compliance with all constitution principles, particularly the no-external-dependencies rule and type hint enforcement. Each commit should represent a logical unit of functionality that maintains the application in a working state.

## Governance

This constitution governs all development activities for the Todo In-Memory Python Console App project. All code contributions must comply with these principles. Amendments to this constitution require explicit approval and must include justification for the changes. Version: 1.0.2 | Ratified: 2025-12-30 | Last Amended: 2025-12-30