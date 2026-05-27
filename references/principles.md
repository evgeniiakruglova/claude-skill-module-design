Architectural principles and definitions. The primary source of the methodology is this file and `inversion.md`.

## Architectural principles

**SRP**, about responsibility.
1. Why does the module exist? A module is accountable to one customer. The customer defines the module boundary.
2. What goes inside? Things that belong to one task go into one module. Things that belong to different tasks go into different modules. This is high cohesion, a consequence of SRP.

**Unix (Pipes and Filters)**, about action and interaction.
1. Each module does exactly one thing and does it well.
2. Modules are designed to work together. The output of one becomes the input of another.
3. Modules are linked by a universal data format (contract). The format must not only be uniform inside the system, it must be commonly accepted and open, so that modules written independently can be connected.
4. The same principle works inside a module: operations form a chain, data flows from one to the next.
5. Side effects are allowed when they are the "one thing" the module does. A module whose job is to write data to storage does so explicitly as its main function. Hidden side effects are forbidden: a transformer module must not secretly change external state.

**Atomicity**, about separation and decomposition.
1. Anything that can be separated must be separated.
2. Split until the unit becomes indivisible. Further splitting creates a dependency between the parts, turning them into non-functional fragments.

**Hierarchy and expansion**, about the two layers of decomposition.
1. The Module, Stage, Operation hierarchy always applies at the conceptual level. Every task is laid out along this hierarchy, from trivial to complex.
2. The physical expansion of the hierarchy (folders, files, infrastructure) is determined by the semantic load of the task: a trivial module can be collapsed down to a single operation file; a complex one expands into the full three-level structure.
3. The conceptual hierarchy does not change, only its materialization changes. This removes the false question "do we need stages?": stages always exist; the only question is whether they need to be physically expanded.
4. Each level of the conceptual hierarchy has its own TEP. In the collapsed case the TEPs of several levels are physically realized by one file but remain conceptually distinct.

**Full isolation**, about boundaries. Each module is a black box.
1. It does not know who called it, and it does not know where the result will go.
2. It knows only its contract: what comes in, what goes out.
3. A module is a black box for other modules but a glass box for the engineer. Isolating business logic does not prevent observability: the state and progress of a module are visible through standard channels (logs, metrics, tracing).

**Composability**, about the ability of modules to assemble into chains, like construction blocks.
1. Each module works on its own, but through the contract it can connect to any other.
2. You can change the order, remove, or add modules. As long as the contracts match, the system works.
3. The contract is the lock and the key. If the format fits, modules connect. If not, they do not.
4. The chain is designed with the possibility of failure at any link. The error-handling strategy (retry, fallback, failure routing) is implemented by separate modules that follow the same principles and operate on contracts. The choice of strategy (halting the chain or continuing with isolated errors) is determined by the TEP of the specific chain.
5. Non-linear topologies (branching, merging, routing) are implemented by specialized modules that follow the same principles. A splitter, a combiner, a router, these are all modules with contracts, not exceptions to the rules.

**Fractality**, about scale.
1. The principles work at any level: inside a module, between modules, between projects.
2. The scale changes, the rules do not.

**DRY**, about a single source of truth.
1. Every piece of knowledge in the system must have a single, unambiguous, authoritative representation. Knowledge is a rule, a decision, a format, not a fragment of code.
2. DRY is subordinate to SRP and Isolation. The module boundary and its customer come first. Inside a module, DRY applies to that module's knowledge. Between modules, DRY applies only to contracts.
3. Similar code in different modules does not violate DRY if it represents different knowledge, serves different customers, and changes for different reasons. Duplication is cheaper than a false abstraction.
4. Extracting common logic is justified only for infrastructure utilities that contain no domain logic. The extracted logic itself becomes a module with a contract.

## Definitions

**System**, modules connected by contracts that work toward one common result. A linear chain is the primary and preferred pattern.
1. A module receives input and passes output through its contract.
2. The topology is determined by the task logic, from raw data to the final result.

**Module**, an independent unit of the system. A composition of stages.
1. Performs one function.
2. Has a clear contract: what it takes as input, what it returns as output.

**Contract**, an agreement between modules, like a business contract.
1. The client (the caller) commits to passing data in the agreed format.
2. The provider (the module) guarantees a result in the agreed format.
3. The contract describes both success and failure. The module always returns a response in a known format, even when it could not complete the work. On failure, the module fails as early as possible and provides clear, contextual information about the cause of the failure.
4. The contract is the only thing that links modules. Not code, not dependencies, only input and output format.

**Operation**, an atomic step inside a stage, required to fulfill the module's contract.
1. An operation is indivisible. You cannot split it further without losing functionality.
2. It has one input and one output.
3. It performs one action.
4. Internal operations of a module are hidden. From the outside only the contract is visible, not the number of steps inside.
5. If an operation becomes needed by several stages in one module, its place is lifted from the stage level to the module level. If it becomes needed by other modules, it grows into a separate module. The rule applies only if the operation represents **the same knowledge** for different customers. If the knowledge is different, duplication is allowed (see DRY).

**What counts as one operation.** "One operation equals one semantic step from the stage's point of view", not "one called function in code". An operation may internally use helper functions, utilities, classes, as long as they **do not have an independent semantic role in the stage**. Test: can I name the helper call as a standalone action that the stage requires? If I **can** (for example, `parse_html` is needed by the stage as a separate step), it is a separate operation. If I **cannot** (for example, `clean_whitespace` is needed only inside `extract_phone_number` and has no meaning at the stage level), it is internal implementation of one operation, not a separate operation. The boundary of an operation is drawn by the semantics of the stage, not by code structure.

**Stage**, a transformation phase inside a module that produces its own TEP. A composition of operations.
1. The output of one stage becomes the input of the next.
2. Each stage has its own TEP, the intermediate product required by the next stage or by the module's final TEP.
3. A stage implements exactly one change in the semantic nature of the data (for example: URL, downloaded content, parsed structure). Stages are not nested. The hierarchy is strictly three levels (Module, Stage, Operation). If several changes in the nature of the data appear inside one stage, that is several stages, not one stage with substages. If they form a logically connected group under a common name, that is a signal the group has outgrown into a separate module.
4. A stage contains one or more operations. The count is determined by the task.
5. If a stage becomes needed by other modules directly, it has outgrown into a module.

**Criterion for a change in the semantic nature.** The semantic nature of data changes when, after the transformation, the data becomes **a different entity**, not an improved version of the previous one. Test: name the input with a single noun without adjectives, name the output the same way. If you get **different nouns** ("URL" to "HTML", "HTML" to "product structure", "bytes" to "image"), this is a change in nature, a stage boundary. If you get **the same noun with a qualifier** ("text" to "text" with the adjective "clean", "array" to "array" with the adjective "sorted", "record" to "record" with the adjective "validated"), this is not a change in nature; these are operations inside one stage. A special case is aggregation (single item to collection or the other way around). That is a change in nature because cardinality changes and the next consumer's contract changes.

**Extension of the criterion for edge cases.** The noun test is a primary heuristic, not the final criterion. The substantive criterion is broader: a change in nature is **a substantive change in the contract for the next consumer** (new guarantees, new capabilities, new lifecycle), not any change in values and not necessarily a change in the word in the name. If the noun test says "not a change", you still need to check two special cases:

1. **Qualitative transformation:** the noun is the same, but a change in quality or state gives the next consumer **new capabilities or guarantees**. Test: will the next handler do something **new** that it could not do before? If yes, this is a change in nature. Example: `image (low resolution)` to `image (high resolution)`. Downstream gets new capabilities (larger print, more accurate AI analysis, better final product quality). Counterexample: `text` to `text (with trimmed whitespace)`. No new capabilities. Downstream behaves the same. This is not a change in nature; this is a preparatory operation inside the stage.

2. **Stateful composition:** the entity gains or changes significant **accompanying state** (context, history, session, metadata) that has its own lifecycle. Example: `image` to `image plus chat-session`. The output is no longer a single image but a composite entity with its own identity, lifetime, and operations (start/continue/close).

If at least one of the two cases fires, this is a change in nature, even if the noun test said "not a change". If neither fires, these are operations inside one stage.

**TEP (Target End Product)**, the reason for existence, the result of activity of any unit of the system.
1. Target, needed by the next link in the chain.
2. End, finished, ready for use without rework.
3. Product, a concrete result, not a process.
4. The TEP of each level is a sub-product for the next.
5. Without a TEP, a unit has no right to exist.

"Valuable" (or "target") here is a technical term, not an evaluative one. It is a relative property: value is defined by the need of the next link, not by the absolute importance of the product. A trimmed string is valuable if a date parser is waiting for it. A normalized phone number is valuable if a format validator is waiting for it. The TEP rule applies at every level of the hierarchy, from operation to system, without exception.

- **System TEP**, the main result for which the entire pipeline exists.
- **Module TEP**, a sub-product in the chain of modules, required by the next module or by the system TEP. The contract describes its format.
- **Stage TEP**, the intermediate product of a transformation phase inside a module, required by the next stage or by the module's final TEP.
- **Operation TEP**, the result of one step inside a stage, required by the next operation or by the stage's final TEP.
