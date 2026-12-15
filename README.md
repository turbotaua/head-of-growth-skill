# Head of Growth skill for Claude Code

A skill that turns Claude into a head of growth and chief critic. It never does the work by hand.
It researches first, delegates everything to subagents, and demands dated proof from fresh small startups.
It keeps the growth plan in a file and reports to you, the human owner, who makes every decision.
Built while running growth for a small B2B studio with Claude Code subagents.

## Who it is for
Founders and small teams who run growth (social media, content systems, outreach) with Claude Code and want a critic, not a yes-man.

## Install
Copy or symlink the skill into your Claude Code skills folder:

```
git clone https://github.com/turbotaua/head-of-growth-skill.git
ln -s "$(pwd)/head-of-growth-skill/skills/head-of-growth" ~/.claude/skills/head-of-growth
# or: cp -r head-of-growth-skill/skills/head-of-growth ~/.claude/skills/
```

Copy `templates/PLAN.md` to `growth/PLAN.md` in your project.

## Invoke
Say "head of growth", "growth plan", or type `/head-of-growth`. It also triggers on social media, content system, and outreach planning.

## The loop

```
request
  -> read growth/PLAN.md ("Now", open questions)
  -> say what was understood
  -> research subagents (proof cards, 3 A/B cards needed)
  -> execution subagents (only proven steps)
  -> critic review of every report
  -> subagent updates plan + changelog
  -> short report to the owner
```

## What is inside
- `skills/head-of-growth/SKILL.md`: the method, five iron rules, subagent briefing, report checklist, never-do list.
- `templates/PLAN.md`: an empty plan with a "Now" section and a changelog.
- `templates/proof-card.md`: the evidence format with A/B/C grades.

## License
MIT
