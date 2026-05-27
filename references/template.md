Module template. Every new module in the pipeline starts with this blueprint.

## The expansion principle

See the "Hierarchy and expansion" principle in `principles.md`. Brief summary: the Module, Stage, Operation hierarchy always operates at the conceptual level, while the physical structure of a module expands exactly as much as the semantic load of the task requires.

Below are the two limit points of expansion. Intermediate forms are allowed. Conditions for choosing the form are in the "When to expand a stage" section.

## Collapsed form

Stages exist conceptually but are physically collapsed down to files at the module level. There are no stage folders in the structure.

```
module_name/
├── __init__.py            ← public API: schemas + run
├── __main__.py            ← entry point: python -m module_name
├── config.py              ← ModuleConfig (sub-config from PipelineConfig)
├── client.py              ← Gateway to the external service (transport)
├── storage.py             ← saving/loading data
├── schemas.py             ← internal module contract (Pydantic)
├── exceptions.py          ← error contract
├── validators.py          ← input parameter validation (if any)
└── tests/
    ├── test_client.py
    ├── test_schemas.py
    └── test_validators.py
```

## Expanded form

Every stage is expanded into its own folder with an orchestrator and (when needed) its own triad.

```
module_name/
├── __init__.py            ← public API: schemas + run
├── __main__.py            ← entry point
├── config.py              ← ModuleConfig (root, contains stage sub-configs)
├── schemas.py             ← internal module contract + inter-stage schemas
├── exceptions.py          ← error contract
│
├── stage_1/
│   ├── __init__.py
│   ├── orchestrator.py    ← orchestrates the stage's operations
│   ├── <operation>.py     ← operation: one semantic step
│   ├── config.py          ← Stage1Config (sub-config from ModuleConfig)
│   ├── client.py          ← Gateway to an external service
│   └── storage.py         ← saves stage data
│
├── stage_2/
│   ├── __init__.py
│   ├── orchestrator.py
│   ├── <operation>.py
│   ├── config.py
│   ├── client.py
│   └── storage.py
│
└── tests/
    ├── test_schemas.py
    ├── stage_1/
    └── stage_2/
```

### Where operations live

In the collapsed form operations can live:
- as functions inside `client.py`, if the operation equals a call to the external service (for example, `generate_image` inside `generation/client.py`);
- as methods of a module wrapper class (`analyzer.py`, `prompter.py`, `editor.py`), if the module is stateful and encapsulates dependencies through its constructor;
- as separate files `<operation>.py`, if the operation is autonomous and does not depend on client/storage.

In the expanded form operations live inside `stage_*/` next to `orchestrator.py`, as separate files `<operation>.py`. The orchestrator coordinates the calls to the operations in the stage.

## Rules

### Triad (law)

The composition and roles of the triad (Config, Client, Storage) are described in `conventions.md`. Here we cover the rules for tying the triad to a level inside the module template.

**Where the triad lives:**
- if all stages of the module use a shared external service, the triad lives at the module level;
- if a stage works with its own external service, the triad lives at the stage level;
- if there are no external services, there is no triad;
- combinations are allowed: a module triad for the shared service plus a stage triad for the specific one. The levels do not exclude each other.

**One owner per Config/Client/Storage.** The triad is not duplicated or spread between levels: the same setting cannot live in both Config of the module and Config of the stage at the same time. If you feel tempted to duplicate, the boundary is drawn incorrectly.

**The triad is not attached to an operation.** If an operation needs its own Config/Client/Storage, that is a sign it is actually a stage with one operation. Expand it into a stage.

**Initialization:** Config, validation (fail-fast), injection into Client and Storage.

### Contracts

- **Internal contract** (schemas.py), data structures inside the module. May change freely.
- **Public contract** (contracts/ at the pipeline level), the module's input and output. Changes require coordination.
- A module imports public schemas from contracts/, not from neighboring modules.

### Naming

- Module directory: `dna-{name}/` (kebab-case)
- Python package: `dna_{name}/` (snake_case)
- Config class: `{Name}Config`
- Stages: named by the meaning of the operation (`harvesting/`, `refinement/`, `analysis/`)

### When to expand a stage

A stage always exists conceptually (see the "Hierarchy and expansion" principle in `principles.md`). Here we cover the criteria for physically expanding it into its own folder.

A stage is expanded when **at least one** of the conditions holds:
- the stage has its own coordination logic (orchestrator with conditions, loops, branches) on top of calls to its operations;
- the stage requires its own triad (Config/Client/Storage), distinct from the module triad;
- the stage's implementation makes the module hard to read in one file;
- the meaning of the stage is independent enough to deserve its own name in navigation (for example, `harvesting/`, `refinement/`, `analysis/`).

If none of the conditions hold, the stage stays collapsed as files at the module level.

### When a stage outgrows into a module

If a stage becomes needed by other modules directly, it has outgrown into a module. Move it up to the pipeline level.
