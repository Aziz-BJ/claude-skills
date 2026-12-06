# Claude skills

Twenty Claude skills. Each folder contains a `SKILL.md`.

## Standalone skills

| Skill | What it does |
|---|---|
| `ib-learning-notes-v2` | IB Diploma learning guides that teach a topic from scratch, then test it |
| `ib-learning-notes` | Compact, table-first IB study notes |
| `apple-design` | Apple-style interface design and fluid motion for the web |
| `ground-truth` | Honest, anti-sycophancy critique of plans and work |
| `pilot-fish` | Route work to the cheapest capable model |

## Superpowers (install all 15 together)

`superpowers` is a router that chains the other skills in this group, so install the whole set.

| Skill | What it does |
|---|---|
| `superpowers` | Router that chains the coding-workflow skills below |
| `using-superpowers` | Tells Claude to check for and invoke relevant skills before responding |
| `brainstorming` | Turn an idea into an approved design before any code |
| `writing-plans` | Write a detailed implementation plan from a spec |
| `executing-plans` | Execute a written plan with review checkpoints |
| `subagent-driven-development` | Run a plan with a fresh subagent per task and two-stage review |
| `test-driven-development` | Write the failing test first, then the code |
| `systematic-debugging` | Find the root cause before proposing any fix |
| `verification-before-completion` | No success claims without fresh verification evidence |
| `dispatching-parallel-agents` | Split independent problems across parallel agents |
| `using-git-worktrees` | Set up an isolated workspace for feature work |
| `requesting-code-review` | Get a reviewer subagent to check work before merging |
| `receiving-code-review` | Handle review feedback with technical rigor |
| `finishing-a-development-branch` | Choose how to merge, PR or clean up when work is done |
| `writing-skills` | Create and test new skills |

To use one, zip its folder and add it under Settings > Capabilities > Skills in Claude.
