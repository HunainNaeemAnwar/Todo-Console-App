# Todo Console App

A simple Python console application for managing tasks in memory. Features a clean command-line interface with natural language timestamp formatting.

## Features

- Add tasks with title and optional description
- List all tasks with completion status and timestamps
- Mark tasks as completed
- Update task title and/or description
- Delete tasks
- Case-insensitive duplicate title prevention
- Natural language timestamps (Just now, 5 minutes ago, 3 hours ago, etc.)
- Interactive mode for multiple commands in single session

## Requirements

- Python 3.8 or higher
- No external dependencies (uses Python standard library only)

## Installation

No installation required. Clone the repository and run directly.

## Usage

### Interactive Mode (Recommended)

Use interactive mode to run multiple commands in a single session where tasks persist in memory:

```bash
python3 src/main.py interactive
```

Then enter commands at the `todo>` prompt:

```bash
# Add a task
todo> add -t "Buy milk" -d "2 liters"
Task added: [ID:1] Buy milk (Pending)

# List all tasks
todo> list
1. [ ] Buy milk | Created: Just now
   Description: 2 liters

# Complete a task
todo> done -i 1
Task completed: [ID:1] Buy milk

# Update a task
todo> update -i 1 -t "New title" -d "New details"
Task updated: [ID:1] New title

# Delete a task
todo> delete -i 1
Task deleted: [ID:1] New title

# Get help
todo> help

# Exit
todo> exit
Goodbye!
```

### One-Shot Commands

Each command runs independently (tasks don't persist between commands):

```bash
# Add task
python3 src/main.py add -t "Buy milk" -d "2 liters"

# List tasks
python3 src/main.py list

# Complete task
python3 src/main.py done -i 1

# Update task
python3 src/main.py update -i 1 -t "New title" -d "New details"

# Delete task
python3 src/main.py delete -i 1

# Get help
python3 src/main.py --help
```

### Available Commands

| Command | Description |
|---------|-------------|
| `add -t "<title>" [-d "<description>"]` | Add a new task (title required, description optional) |
| `list` | List all tasks with their status and creation time |
| `done -i <id>` | Mark a task as completed |
| `update -i <id> [-t "<title>"] [-d "<description>"]` | Update a task's title and/or description |
| `delete -i <id>` | Delete a task |

## Project Structure

```
src/
├── main.py              # Application entry point
├── models/
│   ├── __init__.py
│   └── task.py          # Task data model
├── services/
│   ├── __init__.py
│   └── task_service.py  # Business logic for task operations
└── cli/
    ├── __init__.py
    └── cli_app.py       # CLI interface using argparse
```

## Important Notes

### In-Memory Storage

This application stores all tasks **in memory only**. This means:

- Tasks persist **only during a single Python session** (interactive mode)
- When you close the terminal or restart the app, **all tasks are lost**
- This is intentional per the feature specification (FR-011, DS-003-DS-005)
- No files, databases, or any form of persistent storage are used

### How to Keep Tasks Between Commands

To keep tasks visible across multiple commands, use **interactive mode**:

```bash
python3 src/main.py interactive
```

In interactive mode, you can run as many commands as you want, and they all share the same in-memory task list.

### Use as a Python Module

You can also import and use the task service in your own Python scripts:

```python
from services.task_service import add_task, get_all_tasks, complete_task, update_task, delete_task

# All operations persist in the same script
task = add_task("Buy milk", "2 liters")
all_tasks = get_all_tasks()
complete_task(1)
updated = update_task(1, title="New title")
deleted = delete_task(1)
```

## Timestamp Format

The application displays timestamps in natural language format:

| Time Range | Format |
|-------------|--------|
| Less than 1 minute | `Just now` |
| 1-59 minutes | `X minutes ago` (e.g., `5 minutes ago`) |
| 1-23 hours | `X hours ago` (e.g., `3 hours ago`) |
| 1-6 days | `X days ago` (e.g., `2 days ago`) |
| More than 7 days | Full date format (e.g., `2025-12-30`) |

## Error Handling

All error messages are sent to stderr and follow this format:

```
ERROR: [message]
```

Common errors include:
- `ERROR: Task title is required` - When trying to add a task without a title
- `ERROR: A task with this title already exists` - When trying to add/update a duplicate title (case-insensitive)
- `ERROR: Task with ID X not found` - When trying to operate on a non-existent task
- `ERROR: At least one of --title or --description must be provided` - When trying to update without any changes

## Duplicate Title Prevention

The application prevents duplicate task titles using these rules:

- Titles are compared **case-insensitively**
- Leading and trailing whitespace is trimmed before comparison
- Examples:
  - `"Buy milk"` and `"  BUY MILK  "` are considered duplicates
  - `"Buy milk"` and `"buy  milk"` are considered duplicates

## Performance

All operations complete in under 2 seconds (target < 2 seconds):
- Add task: < 0.001s average
- List 100 tasks: < 0.001s average

## License

This is a sample project for demonstration purposes.
