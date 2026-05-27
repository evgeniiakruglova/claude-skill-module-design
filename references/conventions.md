## Infrastructure triad

Config, Client, Storage are three utility modules for communication with what is outside: APIs, databases, environment settings.

1. Each is responsible for its own thing: settings, communication, storage.
2. Changing one does not affect the others.

### Definitions

**Config**, the source of truth for settings.
- Knows where to read parameters (env, file, secrets).
- Does not know what they are for, it just hands them back.
- TEP: validated settings, ready to use.

**Client**, a translator (Gateway) between the module and an external service.
- Knows how to talk to the API (request format, authorization, term translation).
- Does not know business logic, only transport.
- Resilience policies (retry, timeout, circuit breaker) live in a separate layer that wraps the Client, not mixed into its logic.
- TEP: a response from the external service in a usable format.

**Storage**, the keeper of state. This is a role, not a single file.
- For every type of storage (DB, cache, file system) there is a dedicated module that implements a shared contract.
- Knows how to save and fetch data.
- Does not know what the data means, only where it lives and how to fetch it.
- TEP: data on request, or confirmation of a write.

### Initialization

Config is loaded first and validated at startup. An invalid Config makes the application crash immediately (fail-fast). The validated Config is injected into Client and Storage through the constructor.

Order: Config, validation, Client, Storage.

### Separation principle

Each triad module changes for its own reason:

- Config, new parameter, new source. Example: added a new API key.
- Client, the external API changed. Example: Claude bumped from v2 to v3.
- Storage, different store. Example: JSON to a Supabase database.

### Rule

One reason for change, one module.

1. The API changed, you touch only the Client.
2. The store changed, you touch only the Storage.
3. A setting was added, you touch only the Config.

If a change requires edits in several places, the boundary is wrong. Exception: cross-cutting concerns (logging, metrics, authorization) by their nature touch several modules. This is not a boundary error. For them you use decorators, middleware, or separate services.
