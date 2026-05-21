# OOSP Engineering Standard

> [简体中文](oosp.md)

Language-agnostic, fits any program. Referencing this file from CLAUDE.md means it must be followed.
MUST = mandatory; SHOULD = default, deviations must be justified in the change notes.
The hooks in Section 14 are the real enforcement point: after reading them, the AI must check whether the project has them wired up, and prompt the user to install any that are missing — do not skip.

## 0. Every task

- First decide: which layer, the interface (in / out / errors), the invariants; then write tests; then implement; finally run the Section 15 self-check and actually run the tests.
- To change legacy code, read Section 13 first: migrate incrementally, never pile onto old code.

## 1. Core principles

- Layering; one class per business object; utility functions in the common layer; composition over inheritance; stateless logic and data-as-objects; write for the reader.
- Convention over configuration: fixed conventions (layering, naming, file paths, test locations) replace configuration and per-case decisions.

Every requirement adds entropy. Reduce it actively:

- Deletion over addition: first look for what to delete or merge; remove old paths / fields / branches immediately.
- With each requirement, migrate the code it touches into the standard structure and delete the old (see Section 13).
- Eliminate special cases: design errors into normal cases (empty list instead of null, sensible defaults) to cut branches.
- One way to do each thing: keep a single standard pattern per kind of task (uniform return, shared template, uniform class definition).
- Do not introduce an abstraction that does not pay back its own complexity; do not write code for requirements that do not exist.

## 2. Layering

- Web / App / Service sit on one tier (entry points, callers) and all call down into API; API → Business → DataAccess; Common holds utility functions (non-business, e.g. DB connections), callable by every layer.
- API is the unified interface, usually exposed over HTTP; with a separated frontend/backend, the backend provides the HTTP-API. Service means the program itself is an API program.
- Calls go top-down only; no reverse calls, no cross-layer calls, no cycles.
- One class per business object (userBusiness, orderBusiness); never let one class manage several objects; cross-object use cases are orchestrated in the API layer.
- Data lives in objects (the model layer — instantiable, stateful); every other layer is stateless static classes.
- Naming: project.layer.className, layer suffixes Web/App/Service/Api/Business/DataAccess, data entities use Info; file paths mirror namespaces.
- API exposes public methods only and returns a uniform shape (success/data/error); every public method must have a test.

## 3. Object orientation

- No inheritance; reuse via composition plus dependency injection.
- Dependencies must be declared explicitly in the class; never grab globals or singletons inside a method body.

## 4. Functions and assertions

- Output depends only on parameters; time, randomness, current user, environment, globals, and IO must be passed in as parameters; separate pure computation from side effects, and a given state has a single mutation entry point.
- Function size, duplication, and recursion are unconstrained: as long as the structure is right and it reads clearly, do not refactor for these.
- All errors must be handled; do not write an `if` for an error that types or defaults can eliminate; encode key invariants as assertions in the code.

## 5. Interface contracts

- State input, output, and errors explicitly; mark fields required/optional; errors are a return value — never swallow them or silently return null.
- Side-effecting interfaces must be idempotent; charge-like operations accept an idempotency key; retries use exponential backoff with jitter.
- Use string enums, not integers/booleans; no floats in contracts; evolve by add-first, deprecate-second, drop-last — never add and remove fields in one change.

## 6. Data evolution

- Add a column before dropping the old one; never rename in place; never switch reads and writes in the same deploy.
- Online migration in four phases: dual-write + backfill, switch reads + compare, switch writes, drop old; migrations are idempotent (ALTER with IF [NOT] EXISTS) and must have a rollback script.
- Never reuse a shipped field name for a new meaning; during dual-write, compare automatically and alert on mismatch.

## 7. Config and runtime

- Config comes from environment variables, never hard-coded; backing services (DB, cache, queue) are replaceable attached resources injected via config.
- Separate build, release, run; processes are stateless and disposable; logs go to stdout; fast startup, graceful shutdown.

## 8. Frontend

The frontend (Web/App) only calls API, never Business/DataAccess directly.

- No SPA (single-page app); pages are driven by the backend HTTP-API.
- Pages and components must use a shared template, not one-off each.
- Splitting components: one component does one thing, split by responsibility; presentational components render from props only, container components fetch data (only via API); unidirectional data flow, state kept close, props declared explicitly; compose with slots, do not inherit.
- Splitting styles: no CSS inside pages; styles follow the component and are scoped; colors / spacing / font sizes use central tokens; separate tokens, layout, and theme.
- Splitting templates: templates carry no business logic; variable content via slots; lists use stable keys.

## 9. Testing

- Tests ship in the same commit as the code; for a bug fix, write a reproducing test first; tests run in isolation, with no network, production, or wall-clock dependency.
- Encode key invariants as assertions; every public API method covers normal and error paths, Business and Common fully covered; do not cover the happy path only.
- unit convention: each class maps to a same-namespace, same-name test file under `unit/`; test functions share the name of the function under test; each test class has a `test` entry that calls them all.

## 10. Naming and readability

- Write for the reader, no abbreviations; numeric variables carry units (timeout_ms); comments explain why only.
- Each module and class has a one-line responsibility plus a usage example at the top, kept in sync with changes; no emoji.

## 11. Observability

- Every important state change records time, actor, old value, new value; every failure is uniquely locatable to a code point; logs, metrics, and traces coexist, and entities carry a stable unique ID threaded through all three.

## 12. Human / AI division of labor

- The human decides: what to build, the layering and responsibilities, the interface signatures, the invariants, and the final "does it actually run" verification — never outsourced to the AI.
- The AI does: implementation, naming, loop bounds, boilerplate, readability, concrete test cases.
- AI code counts as done only after a human actually runs it; prefer stable mainstream libraries; give the AI high-signal context (interfaces, signatures, relevant snippets — not the whole repo).

## 13. Refactoring legacy projects

- When a new requirement touches a slice, first migrate that slice into the standard structure, then change it there; never append business logic to a non-conforming file; migrate only the slice you must touch, leave the rest.
- Migration steps: first add tests covering current behavior and keep behavior unchanged; then point callers at the new structure and confirm equivalence; finally implement the new requirement and delete the old.
- One slice at a time, equivalence before adding the requirement, each step reversible; if a slice is too big, split it across requirements.

## 14. Enforcement (hooks)

Wire these into a pre-commit hook plus CI: forbid reading time/randomness inside functions, forbid empty catch, abbreviation check, unit check, emoji check, migration idempotency, all tests pass, public-API coverage met.

```
read time/random  grep -rnE '(Date\.now|new Date\(\)|Math\.random|time\.time\(|currentTimeMillis)' src/
empty catch       grep -rnzE 'catch[^{]*\{\s*\}' src/
migration idem    grep -rnE '^(ALTER|CREATE)' migrations/ | grep -v 'IF NOT EXISTS\|IF EXISTS'
abbreviations     grep -rnE '\b(req|res|tmp|cfg|usr|ctx|val|tbl|hdr|mgr)\b' src/
numeric units     grep -rnE '\b(timeout|interval|delay|size|balance)\s*[:=]' src/ | grep -vE '_(ms|s|ns|bytes|kb|mb|cents)\b'
emoji             grep -rnP '[\x{1F000}-\x{1FAFF}\x{2600}-\x{27BF}\x{2B00}-\x{2BFF}]' src/
```

After reading this section the AI must check whether the project has these hooks and tools wired up, prompt the user to install any missing ones with steps, and not claim compliance until they are in place.

## 15. Pre-delivery self-check

- Lands in the declared layer, no cross-layer / reverse / cyclic calls; one class per business object; stateless logic, data-as-objects; no inheritance
- Function output depends only on parameters, no internal time/random/global/IO reads
- Interface in/out/errors explicit; errors are return values, not swallowed; side-effecting interfaces idempotent
- Frontend: container and presentational separated, calls API only, no SPA, shared template, no CSS in pages
- Public API methods tested for normal and error paths; tests in the same commit as the code
- No abbreviations, numeric units present, no emoji
- Legacy: the slice touched is migrated into the standard structure with behavior preserved first; no business logic appended to old files
- Section 14 hooks and tools present (missing ones flagged); tests actually run
