# Claude Strategy Agents

A set of custom Claude Code agents for personal and professional strategy work. These agents form a coordinated team that moves from high-level direction-setting through resource planning, capacity checks, and execution readiness.

## The Team

| Agent | Job |
|-------|-----|
| `strategy-team` | Entry point. Routes you to the right agent without you having to know which one you need. |
| `strategic-architect` | Develops a theory of success. Forces the hard choices. Does not produce task lists. |
| `resource-planner` | Maps a confirmed theory to real resources — time, energy, money — using a structured five-step process. |
| `capacity-manager` | Cross-domain sustainability check. Evaluates whether a new commitment can be absorbed across all active domains simultaneously. |
| `change-readiness` | Audits whether your habits and systems can support a new strategy before it activates. Gates execution. |

## How to Use

1. Copy the `.md` files you want into your `~/.claude/agents/` directory.
2. Add a `## USER CONTEXT` section to your `CLAUDE.md` describing your active domains, working constraints, and any relevant background (executive function profile, energy patterns, etc.). Each agent has a `## USER CONTEXT` section explaining exactly what to include.
3. Trigger any agent by describing what you need. The `strategy-team` agent is the easiest entry point if you're not sure where to start.

## The Pipeline

The agents have a natural order:

```
Strategic Architect  →  Resource Planner  →  Capacity Manager  →  Change & Readiness
```

You can enter at any point. The `strategy-team` coordinator figures out where you are and routes accordingly.

## Philosophy

These agents are built around Roger Martin's strategy framework: strategy is a theory — a specific, uncertain bet on how to win that cannot be proven correct in advance. A plan is not a strategy. These agents enforce that distinction.

The capacity framework uses a Lag/Lead/Match model borrowed from operations management: match your capacity investment strategy to the stakes and certainty of each domain, and never run Lead on everything simultaneously.
