# Coding Workflow Guide

This guide defines the standard procedure for implementing features in this repository using an AI agent.

## The 3-Step Lifecycle

### 1. Specification (Planning)
- **Tool**: `/specs` folder.
- **Goal**: Define the objective, inputs, outputs, and acceptance criteria.
- **Rule**: Never start coding without an approved spec.

### 2. Task Breakdown (Planning)
- **Tool**: `/tasks` folder.
- **Goal**: Convert the spec into a granular, checkable list of actions.
- **Rule**: Tasks should be small enough to verify individually.

### 3. Implementation (Execution & Verification)
- **Tool**: Root directories + `/tests`.
- **Goal**: Write code, add observability, and pass all tests.
- **Rule**: A task is only "Done" when tests pass and documentation is updated.

## AI Prompting Patterns

- **Starting a feature**: *"Read /specs/new-auth.md and create a task list in /tasks."*
- **Executing work**: *"Implement task #1 and #2 from /tasks/auth-impl.md."*
- **Fixing bugs**: *"The integration test for auth is failing. Analyze the logs and update the task list with a fix."*
