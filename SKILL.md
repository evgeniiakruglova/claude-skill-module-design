---
name: module-design
description: >
  Engineering design methodology that turns any task into a Module, Stage, Operation blueprint with an explicit TEP (Target End Product) at each level, necessary conditions, kill criteria, and Config/Client/Storage triad placement. Use when designing a new module/pipeline/system or AI agent, refactoring architecture, deciding "is this a module or a stage", "should the stage expand into a folder", "where does the triad live"; running a premortem; identifying bottlenecks; defining kill criteria; or when the user mentions TEP, module/stage/operation, SRP, inversion, necessary condition, constraint, premortem, module template, Config/Client/Storage triad, pipeline decomposition. Do NOT use for plain bug fixes without architectural decisions, UI/UX design, marketing copy, or content writing.
---

# Module Design Method

## Overview

A unified design methodology: architectural principles (SRP / Unix / Atomicity / Isolation / Composability / Fractality / DRY) plus inversion navigation (necessary conditions, subtraction, constraint, kill criteria) plus the infrastructure triad (Config / Client / Storage) plus the module template (collapsed or expanded form).

The central question: **"Without what does it fail?"** Decomposition runs from the TEP toward necessary conditions, not from a plan toward steps.

## Base hierarchy

**Conceptual (always three levels):** System, Module, Stage, Operation.
**Physical (expands by load):** collapsed form (stages as files) or expanded (stages as folders).

Each level has its own TEP, a specific product required by the next link.

## Workflow

Apply step by step. Do not skip Step 2. Inversion comes before decomposition, not after.

### Step 1, define the system TEP

One sentence. A specific product, not a process. "Valuable" here is a technical term: value is defined by the need of the next link, not by judgment.

Test: if you remove any single word from the wording, does it become ambiguous? If not, the TEP is blurry.

### Step 2, inversion (before decomposition)

Apply three forms:
1. **Target:** "how to guarantee NOT getting the TEP?"
2. **Premortem:** "the project failed catastrophically. why?" Write the causes as if they already happened.
3. **Attribute:** flip a key property. What if you swap the flow / role / sequence? (TRIZ 13)

From inversion derive:
- **Necessary conditions**, the things without which the system is dead. Format: metric plus threshold plus deadline. Without a metric it is a wish, not a condition.
- **Constraint (bottleneck)**, the weak link that determines throughput. Identification is a hypothesis, verify it with measurement (70 to 80 percent of teams get the bottleneck wrong).
- **Kill criteria**, "if [metric] by [date], then stop". Formulated BEFORE work starts, while thinking is not distorted by sunk resources.

Full model: `references/inversion.md`.

### Step 3, decomposition into modules

For each module, answer:
1. Which **one** customer is it accountable to? The customer defines the boundary.
2. **Contract**, input format, output format, error format. The contract is the only thing that links modules.
3. **TEP**, what it hands off to the next module or to the system TEP.

If a module changes for two reasons, it is two modules. Similar code in different modules does NOT violate DRY if it represents different knowledge.

### Step 4, decomposition of a module into stages

A stage equals exactly one change in the semantic nature of the data. Stages are NOT nested. The hierarchy is strictly three levels.

**Noun test** (primary heuristic):
- Name the input with a single noun, NO adjectives.
- Name the output the same way.
- **Different** nouns mean a stage boundary (`URL` to `HTML`, `HTML` to `structure`, `bytes` to `image`).
- **Same** noun with an adjective means NOT a boundary (`text` to `clean text`, `array` to `sorted array`).
- Aggregation (single item to collection or the other way around) means a boundary (cardinality changes).

**Extension for edge cases**, if the noun test says "not a boundary", check two more conditions:
1. **Qualitative transformation:** does the next consumer get **new capabilities**? (`image (low resolution)` to `image (high)`, yes, new capabilities for printing or AI analysis, this is a boundary). Counterexample: `text` to `text (with trimmed whitespace)`, no new capabilities, NOT a boundary.
2. **Stateful composition:** is accompanying state added with its own lifecycle? (`image` to `image plus chat-session`, a composite entity, this is a boundary.)

If at least one fires, it is a stage boundary, even if the noun test said "not a boundary".

### Step 5, decomposition of a stage into operations

An operation equals one semantic step from the stage's point of view. Not "one function in code".

**Test:** can I name the helper call as a standalone action that the stage requires?
- **Yes** (`parse_html` is needed by the stage as a separate step), it is a separate operation.
- **No** (`clean_whitespace` is needed only inside `extract_phone`), it is internal implementation of one operation.

An operation is indivisible. Splitting further would leave the fragments non-functional.

**Lifting an operation:**
- Needed by several stages of the same module, lift to the module level.
- Needed by other modules, it has grown into a separate module.
- Only if the knowledge is **the same** for different customers. Different knowledge means duplication is justified.

### Step 6, placement of the Config / Client / Storage triad

The triad exists for the boundary between the module and the outside world. One owner per Config/Client/Storage. It is not duplicated between levels.

- All stages use a shared external service, triad lives **at the module level**.
- A stage works with its own external service, triad lives **at the stage level**.
- No external services, no triad.
- Combinations are allowed (module triad for the shared service plus a stage triad for the specific one).

The triad is NOT attached to an operation. If an operation needs its own triad, that operation is a stage with one operation. Expand it into a stage.

**Initialization:** Config, validation (fail-fast), injection into Client and Storage via the constructor.

Full model: `references/conventions.md`.

### Step 7, expand or collapse the stage

A stage always exists conceptually. Physical expansion is a function of semantic load.

A stage expands into its own folder if **at least one** of the following holds:
- it has its own coordination logic (orchestrator with conditions, loops, branches)
- it has its own triad, distinct from the module triad
- the implementation makes the module hard to read as a single file
- the meaning of the stage is independent enough to deserve a name in navigation (`harvesting/`, `refinement/`)

Otherwise the collapsed form, stages as files at the module level.

Both forms: `references/template.md`.

### Step 8, validation with checklists

Run every level through its own checklist. **Any "no" means the unit is wrong, redesign it.**

- Module checklist
- Stage checklist
- Operation checklist

All three: `references/checklists.md`.

### Step 9, inversion report before finalizing

1. Is every failure mode from Step 2 closed by a concrete measure (resource, constraint, monitoring, "do not do this")?
2. Are necessary conditions monitored continuously, not only at the start?
3. Is the constraint verified by measurement, not opinion?
4. Are kill criteria written before the start and tied to a metric plus date?
5. Did the decision pass through both forward **AND** backward thinking?

Inversion without action is a waste of time. Every identified threat becomes a concrete measure in the design.

## Key rules

**Expand by load.** The hierarchy is conceptual. Materialize exactly as much as the semantics require. A trivial module is one file. A complex one uses the expanded template.

**Contract is the only link.** Modules are connected by contracts, not by code and not by imports. The internal contract (inside a module) can change freely. The public contract (between modules) requires coordination.

**Subtraction before addition.** Before adding, ask: "can I solve this by removing something that already exists?" Every addition is a source of fragility. BUT before removing, apply Chesterton's Fence (why does it exist), substitute, reversibility.

**Focus on the constraint.** Improving a non-constraint does not improve the system. Find the bottleneck, use it at 100 percent, subordinate everything to its rhythm, expand it, find the next one (Goldratt, 5 Focusing Steps).

**Negative knowledge is more durable.** A list of "how it fails" is more concrete than a list of "how to succeed". Failure modes are structurally fewer, more tractable (Taleb, Munger).

**Fractality.** All principles work at any level: operation, module, product, business. The scale changes, the rules do not.

## Common Mistakes

| Mistake | Signal | Fix |
|--------|--------|------|
| Stage with substages | "there are phases inside the stage" | split into stages, the hierarchy is strictly three levels |
| Triad on an operation | "this operation needs its own Config" | expand the operation into a stage |
| Duplicated triad | "Config exists in both the module and the stage" | one owner, the boundary is wrong |
| TEP equals a process | "parses data", "processes requests" | TEP is a product, not an action. "parsed product structure" |
| Necessary equals wish | "we need a market", "we need a team" | metric plus threshold plus deadline: "1000 paying customers by September 1" |
| Optimizing a non-constraint | "we improved X, throughput did not grow" | 70 to 80 percent get the bottleneck wrong, verify with measurement |
| Inversion without action | "we ran a premortem, then forgot it" | every failure mode becomes a concrete measure in the design |
| Blind subtraction | "we removed it, things got worse" | Chesterton's Fence plus substitution plus reversibility |
| Inverting the wrong target | "we inverted and got nonsense" | check the TEP first. A wrong target produces false conditions |

## Output: design blueprint

The final artifact is a design blueprint in the format of `assets/blueprint.md`. Fill it in by workflow step. Do not skip sections. An empty section equals an unresolved architectural decision, not a cosmetic gap.

## References

| File | What's inside |
|------|-----------|
| `references/principles.md` | Architectural principles (SRP/Unix/Atomicity/Hierarchy/Isolation/Composability/Fractality/DRY) and definitions (System/Module/Stage/Operation/Contract/TEP) |
| `references/inversion.md` | Navigation principles (Inversion/Asymmetry/Necessary conditions/Subtraction/Constraint/Contradiction/Worst-case context/Limit) and the method's limitations |
| `references/conventions.md` | Config/Client/Storage infrastructure triad |
| `references/template.md` | Module template: collapsed and expanded form, plus rules for tying the triad to a level |
| `references/checklists.md` | Module / stage / operation checklists with examples of passing and failing |
| `assets/blueprint.md` | Final design blueprint template |
