# Design Blueprint: <module_name>

> Fill in every section. An empty section equals an unresolved architectural decision, not a cosmetic gap.
> The artifact is assembled by following the workflow steps in SKILL.md.

---

## 1. System TEP

**One sentence, a specific product, not a process.**

<for example: "A structured product profile with price, attributes, and media, ready for indexing.">

Test: remove any single word, does it become ambiguous?
- [ ] Yes, the wording is tight

---

## 2. Inversion sweep (Step 2)

### 2.1 Target inversion
> How can you guarantee NOT getting the TEP?

- <failure mode 1>
- <failure mode 2>
- ...

### 2.2 Premortem
> The project failed catastrophically. List the causes as if they already happened.

- ...

### 2.3 Attribute inversion
> What if you swap the key roles / flows / sequences?

- ...

### 2.4 Necessary conditions
> Metric plus threshold plus deadline. Without a metric it is a wish.

- [ ] <condition 1: metric / threshold / deadline>
- [ ] <condition 2: ...>

### 2.5 Constraint (bottleneck)
> Where is the bottleneck? Identification is a hypothesis, verify with measurement.

- Hypothesis: <bottleneck>
- Verification method: <measurement / simulation / buffer analysis>

### 2.6 Kill criteria
> "If [metric] by [date], then stop".

- If <metric> below <threshold> by <date>, stop
- ...

---

## 3. Decomposition into modules (Step 3)

### Module: <name>

- **Customer:** <who and why>
- **TEP:** <a specific product needed by the next module>
- **Contract:**
  - Input: <schema>
  - Output: <schema>
  - Error: <schema plus types>
- **Reason for change:** <one reason>

(repeat for every module)

---

## 4. Decomposition of a module into stages (Step 4)

### Module: <name>

| # | Stage | Input (noun) | Output (noun) | Boundary type | Stage TEP |
|---|-------|--------------|---------------|---------------|-----------|
| 1 | `stage_name` | `URL` | `HTML` | different nouns | downloaded HTML |
| 2 | `...` | `HTML` | `ParsedStructure` | different nouns | ... |

Noun test, plus the extension for edge cases: `references/principles.md`.

---

## 5. Decomposition of a stage into operations (Step 5)

### Stage: <stage_name>

- **op_1:** `<name>`, <one action, one input, one output>
- **op_2:** `<name>`, ...

Lifting (should the operation be lifted):
- [ ] Operation is needed by several stages of the same module, lift to the module
- [ ] Operation is needed by other modules, it has outgrown into a separate module

---

## 6. Placement of the Config / Client / Storage triad (Step 6)

| Triad | Level | External service | Justification |
|-------|-------|------------------|---------------|
| Config | module / stage_X / none | , | <why here> |
| Client | module / stage_X / none | <API/service> | <why here> |
| Storage | module / stage_X / none | <DB/file/cache> | <why here> |

- [ ] No setting is duplicated between levels (one owner)
- [ ] The triad is not attached to an operation (otherwise expand the operation into a stage)
- [ ] Initialization: Config, fail-fast validation, injection into Client/Storage

---

## 7. Expand or collapse the stage (Step 7)

For each stage, mark whether at least one expansion condition holds:

| Stage | Own orchestration | Own triad | Unreadable in one file | Independent name | Decision |
|-------|-------------------|-----------|------------------------|-------------------|----------|
| stage_1 | ☐ | ☐ | ☐ | ☐ | collapsed / expanded |
| stage_2 | ☐ | ☐ | ☐ | ☐ | ... |

Final template: see `references/template.md`.

---

## 8. File structure

```
module_name/
├── __init__.py
├── __main__.py
├── config.py
├── ...
```

(full structure for the chosen form, collapsed or expanded)

---

## 9. Validation with checklists (Step 8)

### Module
- [ ] Described in one sentence
- [ ] Explicit contract, success plus error
- [ ] TEP needed by the next module
- [ ] Changes for one reason
- [ ] Replaceable without breaking neighbors

### Every stage
- [ ] Described in one sentence
- [ ] Change in the nature of the data
- [ ] Has its own TEP
- [ ] Exactly one change in nature
- [ ] Replaceable without breaking neighbors

### Every operation
- [ ] Described in one sentence
- [ ] One input / one output
- [ ] Exactly one action
- [ ] Indivisible
- [ ] Replaceable

---

## 10. Inversion report (Step 9)

- [ ] Every failure mode from §2 maps to a concrete measure (resource / constraint / monitoring / "do not do")
- [ ] Necessary conditions are monitored continuously, not only at the start
- [ ] The constraint is verified by measurement, not opinion
- [ ] Kill criteria are written before the start and tied to a metric and date
- [ ] The decision passed both forward **AND** backward thinking

---

## Version

- **Date:** <YYYY-MM-DD>
- **Author:** <name>
- **Status:** draft / review / approved
