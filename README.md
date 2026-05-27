# module-design

> Engineering design methodology as a Claude Code skill.
> Landing page: **https://module-design-skill.vercel.app**

Turns any development task into a blueprint: **Module, Stage, Operation**, with a TEP (Target End Product) at every level, inversion from failure, the Config/Client/Storage infrastructure triad, and a file-structure template.

No "let's think how to break this down." A hard 9-step process that lands on a finished design blueprint.

## Installation

```bash
git clone https://github.com/evgeniiakruglova/claude-skill-module-design ~/.claude/skills/module-design
```

Launch Claude Code. The skill activates automatically on triggers.

## What's inside

| File | What |
|------|-----|
| `SKILL.md` | 9-step workflow, rules, common mistakes |
| `references/principles.md` | Architectural principles (SRP / Unix / Isolation / Composability / Fractality / DRY) and definitions |
| `references/inversion.md` | Inversion navigation (necessary conditions, subtraction, constraint, kill criteria) |
| `references/conventions.md` | Config / Client / Storage infrastructure triad |
| `references/template.md` | Module template: collapsed and expanded form |
| `references/checklists.md` | Module / stage / operation checklists with examples |
| `assets/blueprint.md` | Final design document template |

## Workflow

1. **System TEP** (Target End Product), one sentence, a specific product
2. **Inversion first**, premortem, necessary conditions, kill criteria
3. **Decomposition into modules**, one customer, one contract
4. **Decomposition into stages**, noun test plus extension for edge cases
5. **Decomposition into operations**, atomic step, indivisible
6. **Placement of the Config/Client/Storage triad**, at the correct level
7. **Expand or collapse the stage**, by 4 load criteria
8. **Validation with checklists**, module/stage/operation
9. **Inversion report**, every failure mode mapped to a concrete measure

## Triggers

The skill activates on mentions of:
- "design module X", "break task Y into stages"
- "is this a module or a stage", "should I expand this stage"
- "where does Config/Client/Storage live"
- "run a premortem", "find the bottleneck", "define kill criteria"
- key terms: TEP, module/stage/operation, SRP, inversion, module template, triad

## Applies to

- AI agents and pipelines
- Parsers, ETL, content pipelines
- Backend systems with modular architecture
- Any task that requires decomposition and a contract

## License

MIT

---

Originally created by [Vlad Yasko](https://github.com/yasikvlad). English translation by [Jenya Kruglova](https://github.com/evgeniiakruglova).
