# Project Pulse agent team

The team builds Mona's Project Pulse dashboard by splitting planning, user experience, and implementation across focused agents, with the Orchestrator coordinating their work.

| Agent | Model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the specialists, turns the request into phases, assigns non-conflicting file scopes, integrates the work, and reports the outcome. It does not implement the dashboard itself. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and requirements, then produces an ordered implementation plan with file ownership, dependencies, parallelizable work, risks, edge cases, and validation expectations. It does not write code. | `.github/agents/planner.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Defines and implements the assigned UI/UX work, focusing on usability, accessibility, information hierarchy, interaction flow, responsive behavior, and visual clarity. | `.github/agents/designer.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements assigned application code and support configuration, following existing patterns and validating the result. | `.github/agents/coder.agent.md` |

## How the team works together

The Orchestrator first asks the Planner for a repository-informed plan. It divides that plan into phases, giving each specialist an explicit file scope. The Designer and Coder can work in parallel only when their files do not overlap and neither depends on the other's output; otherwise, the Orchestrator runs their work sequentially. The Orchestrator then checks that the integrated dashboard meets the request and reports the outcome. The learner handles staging, committing, and pushing changes.