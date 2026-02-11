# Antigravity Vibe Coding Template

This project is an **AI-native development template**. It is structured to facilitate high-velocity, high-quality development by separating "thinking" from "doing".

## Why this structure?

In AI-assisted development, the most common failure point is a lack of clear context. By using this template, you ensure that:
1.  **Context is isolated**: The agent knows the rules (`gemini.md`), the goals (`specs/`), and the progress (`tasks/`).
2.  **Safety is built-in**: Tests and observability are required by default.
3.  **Iteration is structured**: Every change follows a predictable Planning -> Execution -> Verification lifecycle.

## Folder Structure

| Folder | Purpose |
| :--- | :--- |
| **`/specs`** | **The "What"**. High-level requirements, API contracts, and user stories. |
| **`/tasks`** | **The "How"**. Granular checklists for the AI to follow during implementation. |
| **`/instructions`** | **The "Rules"**. Reusable AI guidelines (e.g., coding standards, PR templates). |
| **`/context`** | **The "Knowledge"**. Relevant background information for specific domains. |
| **`/tests`** | **The "Proof"**. Unit, integration, and end-to-end tests. |
| **`/observability`** | **The "Visibility"**. Configuration for tracing (Langfuse), logging, and monitoring. |

## The "Spec-First" Coding Flow

To start coding a new feature, follow this two-phase workflow:

### Phase 1: Planning (The "Vibe" Setup)
1.  **Create a Spec**: Write a new `.md` file in `/specs`. Describe the feature's objective and constraints.
2.  **Generate Tasks**: Ask the AI to create a task list in `/tasks` based on the spec.
3.  **Review**: Ensure the tasks align with your vision.

### Phase 2: Execution (The "Vibe" Coding)
1.  **Implement**: Ask the AI: *"Implement the spec in /specs/[feature].md following the tasks in /tasks/[task].md"*.
2.  **Verify**: The AI will write the code and run tests.
3.  **Iterate**: If a test fails, the AI should self-correct and update the task status.

## Getting Started

Try running a "Hello World" flow:
1. Create `specs/hello-world.md`.
2. Tell the agent: *"Let's implement a hello-world endpoint. First, create a task list for me to review."*
3. Once the task list is created in `/tasks`, say: *"Go!"*

---
*Maintained by the Antigravity Team.*
