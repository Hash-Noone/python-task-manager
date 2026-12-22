# Python Task Manager

## Overview

The Python Task Manager is a command-line application for keeping a local to-do list. It uses the Python standard library and saves your tasks between sessions.

## Problem Statement

A plain list records what needs doing but does not distinguish open tasks from finished ones. This project gives each task a completion state and lets you update the list without leaving the terminal.

**Key Features**

- Add tasks with non-blank titles.
- View a numbered list with `✗` for incomplete tasks and `✓` for completed tasks.
- Complete or delete a task by entering its number.
- Save changes automatically and reload the list on startup.

## Getting Started

With Python 3.10 or later installed, run this from the repository root:

```bash
python3 main.py
```

With an empty list, choose **1. Add Task** and enter `Buy milk`. Choose **2. View Tasks** to see `1. [✗] Buy milk`. Choose **3. Complete Task** and enter `1`; the next listing shows `1. [✓] Buy milk`. Choose **4. Delete Task** to remove a task by number or **5. Save and Exit** to close the app.

## Architecture & Design Decisions

- `main.py` runs the interactive menu. `task.py` defines a task with a title and a completion state.
- `task_manager.py` manages the in-memory list. The menu uses one-based task numbers; the manager uses zero-based indexes.
- `storage.py` reads and writes `tasks.json` in the current working directory. Each record has a `title` and a boolean `completed` value. If the file does not exist, the app starts with an empty list. Git ignores the local data file.

## Current Status

The task menu and local persistence are implemented. There is no automated test suite. To check persistence manually, add and complete a task, choose **5. Save and Exit**, then reopen the app from the same directory and choose **2. View Tasks** to see that the task is still marked complete.

## Why This Project Exists

This project demonstrates how a small Python program can separate task state, list operations, terminal interaction, and JSON storage.
