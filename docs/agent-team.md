# Agent team

The Mona's Project Pulse dashboard team is coordinated through **GitHub Copilot CLI in a Codespace**. The custom agents work as follows:

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the project, delegates work to specialists, manages phases and file ownership, and verifies the integrated result. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces an implementation plan without writing code. | `.github/agents/planner.agent.md` |
| **Coder** | GPT-5.5 (copilot) | Implements application logic, fixes bugs, creates assigned runnable-app support files, and validates deterministic, testable behavior. | `.github/agents/coder.agent.md` |
| **Designer** | Gemini 3.7 Flash (copilot) | Defines and implements UI/UX, accessibility, information hierarchy, responsive behavior, and polished Project Pulse dashboard styling. | `.github/agents/designer.agent.md` |

The Orchestrator starts with the Planner's research, assigns implementation to the Coder and visual work to the Designer where scopes permit parallel execution, then verifies that the final dashboard works together.
