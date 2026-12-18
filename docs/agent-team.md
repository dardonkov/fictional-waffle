# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard build.

## Orchestrator

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the specialist team, turns the Planner's strategy into phased tasks, delegates work with clear file scopes and dependencies, verifies the integrated result, and reports progress and outcomes. It does not implement the dashboard itself.
- **Definition:** `.github/agents/orchestrator.agent.md`

## Planner

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies implementation dependencies and edge cases, and produces a practical, ordered plan with file assignments, parallel and sequential work, validation expectations, and open questions.
- **Definition:** `.github/agents/planner.agent.md`

## Coder

- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements the dashboard code and required support configuration, follows repository patterns, keeps behavior explicit and testable, and validates changes. It can create Project Pulse run configuration in `.vscode/launch.json` when assigned.
- **Definition:** `.github/agents/coder.agent.md`

## Designer

- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Designs the polished dashboard experience, including usability, accessibility, information hierarchy, responsive behavior, project cards, status badges, priority treatment, and deterministic CSS hooks for Project Pulse.
- **Definition:** `.github/agents/designer.agent.md`
