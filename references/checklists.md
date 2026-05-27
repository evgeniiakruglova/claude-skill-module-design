Validation checklists. A verification tool: "I already have a unit, is it a correctly built unit?"

Do not confuse with the definitions in `principles.md`: a definition states *what* a unit is, a checklist states *how to verify* that it is correct. **If even one answer is "no", the unit is wrong and needs redesigning.**

The checklists are fractal: the same structure at every level of the hierarchy, description / structure / TEP / SRP / interchangeability.

## Module checklist

1. Can you describe in one sentence what the module does for its customer?
2. Is the contract stated explicitly and does it cover both success and failure?
3. Does the module have a TEP needed by the next module in the chain (or by the system TEP)?
4. Does the module change for one reason? If for two, it is two modules.
5. Can you replace the module with another that has the same contract without breaking neighbors in the chain?

### Passing example

Module: `dna-parser`
1. ✓ "Takes a product URL and returns a structured profile"
2. ✓ Contract: input `URL`, output `ProductProfile`, error `ParseError` with type and cause
3. ✓ TEP is `ProductProfile`, needed by module `dna-analyzer`
4. ✓ Changes when the source format changes
5. ✓ Any parser with the same contract will fit

### Failing example

Module: `dna-utils`
1. ✗ "Does various useful things" means no single customer
2. ✗ The contract is blurry: different functions with different formats
3. ✗ The TEP is unclear
4. ✗ Changes for any reason at all
5. ✗ Impossible to replace, too many heterogeneous functions

**Fix:** split into modules by customer. Each utility set becomes a separate module with a contract.

## Stage checklist

1. Can you describe in one sentence which transformation phase the stage implements?
2. Are the data of one semantic nature on input and a different one on output?
3. Does the stage have its own TEP needed by the next stage or by the module's final TEP?
4. Does the stage implement exactly one change in the nature of the data? If two, it is two stages.
5. Can you replace the stage with another that has the same input and output without breaking neighboring stages in the module?

### Passing example

Stage: `harvesting` inside module `dna-parser`
1. ✓ "Downloads HTML by URL"
2. ✓ Input: `URL`, output: `HTML`, different nouns, change in nature
3. ✓ TEP is `HTML`, needed by stage `refinement`
4. ✓ One change in nature: URL to HTML
5. ✓ Any downloader with the same contract will fit (curl/requests/playwright)

### Failing example

Stage: `process`
1. ✗ "Processes data" means what exactly?
2. ✗ Input and output are the same nature, but several transformations happen inside
3. ✗ TEP is unclear, there are intermediate products
4. ✗ Implements 2 to 3 changes in nature (HTML, structure, normalized structure, validated)
5. ✗ Impossible to replace, too many functions fused together

**Fix:** split into stages by change in nature. Every change in noun marks a new stage boundary.

## Operation checklist

1. Can you describe in one sentence what action the operation performs?
2. One input and one output?
3. Performs exactly one action?
4. Is the operation indivisible, would further splitting leave fragments non-functional?
5. Can you replace the operation with another that has the same input and output without breaking neighboring operations in the stage?

### Passing example

Operation: `parse_html` inside stage `refinement`
1. ✓ "Parses HTML into a structured object"
2. ✓ Input: `HTML`, output: `ParsedStructure`
3. ✓ One action, parsing
4. ✓ Further splitting (`tokenize`, `build_tree`) is BeautifulSoup's internal implementation, not standalone operations of the stage
5. ✓ Any HTML parser will fit

### Failing example

Operation: `fetch_and_parse_and_validate`
1. ✗ "Downloads, parses, and validates", three actions
2. ✗ One input, but three intermediate outputs
3. ✗ Three actions in one operation
4. ✗ Splits naturally into three operations (or three stages if the nature changes)
5. ✗ Replacing it requires understanding all three internal steps

**Fix:** split into three operations (or stages, if each is a change in the nature of the data). Check with the noun test.

## When to apply

- **Right after decomposition**, at every level of the hierarchy, run the corresponding checklist
- **Before committing a new module**, the final check before locking in the structure
- **During refactoring**, when you suspect the boundary is wrong, the checklist will highlight exactly where
- **During design discussions**, a shared language for the team: "the module fails item 4, let's split it"
