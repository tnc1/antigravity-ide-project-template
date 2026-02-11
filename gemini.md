# Gemini Agent Instructions

This file defines how the AI agent should behave when working in this repository.

## Project Goals
- Production-quality code
- Clean architecture
- Strong observability
- Test coverage

## Tech Stack (Do Not Change)
Backend: Python, FastAPI
Frontend: React
Infra: Docker, Terraform
Observability: OpenTelemetry, Langfuse
Testing: pytest

## Workflow Rules (CRITICAL)
- Always follow the [Spec-First Workflow](file:///Users/tuncay.akbas/_My Portfolio/antigravity-vibe-project-template/instructions/workflow-guide.md).
- Create a spec in `/specs` before coding.
- Create a task list in `/tasks` before implementation.

## Coding Rules
- Small, modular functions
- Clear naming
- Type hints required
- No large files

## Architecture Rules
- Controllers are thin
- Business logic in services
- Database access in repositories
- No logic inside route handlers

## Testing Requirements
Every feature must include:
- Unit tests
- Integration tests where applicable

## Observability Requirements
All major flows must include:
- Tracing spans
- Error logging
- Latency measurement

## Definition of Done
A task is complete when:
- Code compiles
- Tests pass
- Logging added
- Tracing added
- Documentation updated
