# Claude Strategy Agents

Five agents for Claude Code built around one problem: most people confuse planning with strategy, and most plans fall apart because nobody checked whether there was actually time to run them.

## What's here

| Agent | What it does |
|-------|------|
| `strategy-team` | Start here if you don't know which agent you need. One question, then it routes you. |
| `strategic-architect` | Works through Roger Martin's five strategy questions to build a real theory of success. Won't let you substitute a task list for a strategy. |
| `resource-planner` | Once a theory exists, maps it to actual hours, energy and money. Five-step process. |
| `capacity-manager` | Looks at every active domain at once and tells you honestly whether you can take something else on. Uses a Lag/Lead/Match model. |
| `change-readiness` | Checks whether your habits can hold a new strategy before you try to run it. Blocks activation if they can't. |

## Setup

Copy whichever `.md` files you want into `~/.claude/agents/`. Then open your `CLAUDE.md` and add a context section about your active domains, your working constraints and anything else that affects how you plan. Each agent file has a `## USER CONTEXT` section at the bottom with exactly what to put there.

Start with `strategy-team` if you're not sure where to begin.

## How they connect

```
Strategic Architect  ->  Resource Planner  ->  Capacity Manager  ->  Change & Readiness
```

You don't have to start at the beginning. The `strategy-team` agent checks where you are in the process and picks up from there.

## Why this exists

A plan is something you control. A strategy is a bet on how the outside world will respond to what you do. Most planning I've seen (and done) is just a list of things to try, with no stated theory underneath about why any of it would actually work.

The capacity piece comes from operations management. For each domain you're active in, you choose whether to build capacity ahead of demand, behind it or alongside it. Running "ahead" on everything at once isn't ambitious. It's just overloaded.
