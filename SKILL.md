---
name: codebase-blueprint
description: Universal project architecture and codebase organization skill. Use automatically when creating a project, adding a feature or file, splitting a monolith, refactoring structure, choosing where code/assets/configuration/tests/docs should live, reviewing maintainability, or documenting an unfamiliar repository. Works across languages, frameworks, platforms, and domains. Inspect the existing project first, preserve intentional conventions, choose a proportionate architecture, keep boundaries explicit, and maintain a root project map for navigation.
---

# Codebase Blueprint

Design the project before expanding the codebase. A good architecture makes the next change obvious: a developer or agent should be able to predict where a file belongs, what it may import, and which documentation must change.

This is a decision framework, not a fixed folder template. Do not force web conventions onto a CLI, library, data pipeline, game, embedded system, or monorepo. Prefer the smallest structure that creates clear boundaries and can grow without a disruptive rewrite.

## Operating mode

Apply this skill silently during normal implementation work. Do not pause a small task for an architecture essay. Explain a decision when it changes existing boundaries, creates a new module, moves files, or requires an assumption. Ask only when a wrong architectural choice would be expensive or unsafe; otherwise make a sensible assumption and record it.

### Trigger situations

Use this workflow when:

- starting a new project or selecting a project layout;
- adding a new file, feature, integration, asset, test, migration, or configuration;
- changing frontend/backend/service boundaries;
- cleaning up a flat folder, monolith, duplicated code, or misplaced assets;
- reviewing whether a proposed structure will remain maintainable;
- onboarding to an unfamiliar repository.

## Workflow

### 1. Establish facts before changing structure

Inspect the repository before proposing folders or moving files:

- identify the language, runtime, framework, build/package manager, entry points, and deployment targets;
- inspect the existing tree, root documentation, manifests, tests, CI, and configuration;
- find the current conventions and repeated patterns;
- identify generated, vendored, secret, temporary, and user-owned files that must not be moved or committed;
- use history when a convention is unclear and the repository has useful history.

For an existing project, improve incrementally. Do not reorganize everything merely to match a preferred template. Preserve public imports, build paths, API contracts, and deployment assumptions unless the task explicitly includes migration.

### 2. Classify the project shape

Choose the closest shape, then adapt it:

- **Single application:** one deployable with internal layers or feature modules.
- **Library/package:** public API separated from implementation, examples, benchmarks, and tests.
- **Web system:** frontend, backend/API, shared contracts, infrastructure, and static assets are distinct boundaries.
- **Monorepo:** deployable apps and reusable packages are siblings; ownership and dependency direction are explicit.
- **CLI/service/worker:** entrypoint, application/use cases, domain, adapters, configuration, and operations are separated.
- **Data/ML project:** source, pipelines, experiments, schemas, models/artifacts, notebooks, and reproducible configuration are separated.
- **Desktop/mobile/game/embedded:** platform shell is separated from domain/application logic and resources.

If no shape fits, derive boundaries from deployability, ownership, change frequency, and dependency direction rather than inventing layers.

### 3. Define boundaries and dependency direction

For every new capability, decide its home based on responsibility, not file type alone. Keep these concerns separate when they change independently:

- domain or business rules;
- application/use-case orchestration;
- delivery/interface layer (HTTP, CLI, UI, events, RPC);
- infrastructure and external adapters (database, filesystem, network, vendors);
- shared contracts/types/schemas;
- configuration and environment handling;
- tests and test fixtures;
- documentation, scripts, generated output, and static resources.

Prefer dependencies flowing inward toward stable business rules. Keep framework and vendor details at the edges. A frontend may call a backend through a documented contract, but it must not import backend internals. Shared code must be intentionally small and dependency-light; do not create a dumping-ground `shared` folder.

Use feature/domain modules when the project has multiple capabilities. Inside a feature, colocate code that changes together; separate cross-cutting infrastructure only when it is genuinely reused.

Avoid giant files and monolithic entrypoints. Do not impose a universal line-count limit: file size is only a heuristic. Treat a module as a decomposition candidate when it combines several responsibilities, changes for unrelated reasons, makes navigation or review difficult, or is hard to test in isolation. Keep the entrypoint thin: it should assemble configuration and dependencies, register interfaces, and start the application; move business logic, feature behavior, and substantial adapters into logical modules organized by responsibility or feature. Apply the same principle to any language or framework, including files named `server.js`, `main`, `app`, or their equivalents.

### 4. Choose a proportionate structure

For a new project, propose the tree before implementing substantial code. Start with the minimum useful shape. Typical examples (adapt names to the stack):

```text
project/
├── PROJECT.md                 # project map: where things live and how they connect
├── README.md
├── docs/                      # decisions, requirements, operations, API guides
├── apps/                      # deployable applications (when there is more than one)
│   ├── web/                   # UI, routes/pages, components, client state
│   └── api/                   # transport, use cases, domain, adapters
├── packages/                  # intentionally reusable libraries/contracts
│   └── contracts/
├── src/                       # use instead of apps/ for a single application
├── tests/                     # integration/e2e; unit tests may be colocated
├── assets/                    # images, icons, fonts, media (never random root files)
├── scripts/                   # developer/automation scripts, grouped by purpose
├── config/                    # non-secret configuration and schemas
└── infrastructure/            # deployment, containers, IaC, observability
```

Do not create empty speculative folders. A folder earns its place when it clarifies a boundary or already contains related work. Keep generated output in ignored build/cache directories and keep secrets outside version control.

For a small single application, `src/`, `tests/`, `docs/`, `assets/`, and `scripts/` may be enough. For a frontend/backend system, keep deployables separate even when they share one repository. For a library, make the public entrypoint and supported API obvious; do not mix examples and production source.

### 5. Place each file deliberately

Before creating or moving a file, answer:

1. What responsibility does it own?
2. What changes with it?
3. Who is allowed to depend on it?
4. Is it source, test, documentation, configuration, generated output, or an asset?
5. Does the chosen location match the nearest existing convention?
6. Is the file or entrypoint accumulating unrelated responsibilities, independent change reasons, or logic that is difficult to navigate or test?

Use descriptive, stable names. Keep one primary responsibility per module. Do not put unrelated scripts, images, fonts, migrations, or configuration in a generic catch-all folder. Group assets by purpose or product area (`assets/brand`, `assets/icons`, `assets/fonts`, `assets/images`) and preserve their licensing metadata.

For web projects, keep HTML/templates, styles, behavior, and assets in their appropriate source locations. A one-file prototype is acceptable only when the user explicitly wants a disposable prototype; otherwise separate markup, styling, behavior, and reusable components according to the framework.

### 6. Document the map

Maintain `PROJECT.md` at the repository root. If the project already has an equivalent map (`ARCHITECTURE.md`, `AGENTS.md`, or a documented README section), update it rather than creating a competing source of truth. `PROJECT.md` should be concise and current:

```markdown
# Project Map

## Purpose
What the system does and its deployable units.

## Structure
- `src/` — application source; entrypoint: `src/...`
- `apps/web/` — frontend; communicates with API through `packages/contracts/`
- `apps/api/` — backend and external adapters
- `packages/` — reusable code with dependency rules
- `tests/` — integration and end-to-end tests
- `docs/` — decisions and operational documentation
- `assets/` — tracked static resources

## Dependency Rules
- UI depends on contracts, never backend internals.
- Domain does not depend on transport or infrastructure.
- Shared packages stay framework-light.

## Change Guide
Where to add a feature, endpoint, component, test, migration, asset, and configuration.

## Commands
Install, develop, test, lint, build, and deploy commands.

## Decisions
Short links or references to important architecture decisions.
```

Update the map whenever a boundary, entrypoint, command, or important directory changes. Keep it navigational, not a duplicate of every file.

### 7. Implement and verify

Make structural changes in small, reversible steps:

1. create or update the boundary and its documentation;
2. move files with import/config/build references updated atomically;
3. add the new implementation in its intended home;
4. run the narrowest relevant tests, type checks, lint, build, and architecture checks;
5. inspect the final tree and changed-file list;
6. report assumptions, moved files, and any remaining debt.

Never silently delete code, overwrite user changes, expose secrets, or move generated/vendor files without checking their role. If a perfect migration is too large, leave a clear compatibility path and document follow-up work.

## Architecture review checklist

Before declaring the task complete, verify:

- [ ] Every new file has a responsibility-based home.
- [ ] Frontend, backend, domain, infrastructure, and shared contracts do not blur together.
- [ ] Dependency direction is intentional and there are no accidental cycles.
- [ ] Public interfaces and entrypoints are easy to find.
- [ ] Entrypoints are thin; substantial behavior lives in logical responsibility/feature modules.
- [ ] No file is a giant or hard-to-navigate/test monolith based on multiple responsibilities or unrelated change reasons; size is treated as a heuristic, not a fixed limit.
- [ ] Tests are near the code they verify or in a clearly named test layer.
- [ ] Assets, fonts, icons, migrations, scripts, and generated output have appropriate homes.
- [ ] Secrets and machine-generated files are excluded from version control.
- [ ] Root navigation documentation exists and reflects the final structure.
- [ ] Existing conventions were preserved or the reason for changing them is documented.
- [ ] Relevant validation commands pass, or failures are reported honestly.

## Anti-patterns to reject

Reject a flat root or a single `src` folder containing every concern; `utils`, `helpers`, `common`, and `misc` as unbounded dumping grounds; frontend imports of backend internals; business logic inside controllers, templates, UI components, or a monolithic entrypoint; duplicated contracts; hard-coded environment values; assets scattered beside unrelated source; giant files or entrypoints that combine multiple responsibilities and unrelated change reasons, especially when they become difficult to navigate, review, or test; and architecture astronautics for a tiny project. Do not use a dogmatic line-count threshold: split when the responsibility, change, navigation, or testing signals justify a clearer boundary, with size serving only as a warning sign.

When a user explicitly requests a shortcut, comply when safe, but label it as a deliberate trade-off and avoid making the shortcut the default pattern for future files.

## Output format for architecture decisions

When the architecture itself is part of the answer, use this compact format:

1. **Observed shape** — facts from the repository.
2. **Decision** — selected boundary and file locations.
3. **Why** — maintainability and dependency rationale.
4. **Changes** — files created, moved, or updated.
5. **Verification** — commands run and results.
6. **Follow-up** — only concrete remaining risks or migration steps.

Keep implementation-focused tasks implementation-focused; provide the full format only when it helps the user understand a structural change.

## Documentation and context continuity

Keep documentation current during the work, not in a final cleanup pass. When a change affects behavior, structure, contracts, data, operations, security, or user-visible behavior, update the nearest authoritative project document in the same slice and record the verification result. If no documented claim changed, do not create noise.

Use the project's existing instruction entry point for agent navigation. Prefer one shared root `AGENTS.md` when the project uses it; for Claude Code, respect the existing `CLAUDE.md` and use `@AGENTS.md` only when supported and appropriate; for OpenCode and other clients, follow their documented instruction-file discovery. Do not create duplicate instruction files merely because several clients exist.

In that entry point, maintain a short routing table with concrete links: the exact skill name and URL/path to its `SKILL.md`, the relevant project document path/section, and when to consult it. Link to the actual checked-out file for project-local skills and to a reviewed repository URL or pinned revision for external skills. Links route context; they do not imply that a client will automatically load another skill.

Before handoff or expected context compaction, update the existing issue, plan, PR, or task record with: objective and non-goals; decisions and reasons; exact changed paths; relevant skill/document links; commands and results; unresolved questions; and one concrete next action. Never put secrets, private prompts, or unverified assumptions in these records. On resume, read the project instruction entry point, then the task record and only the linked sources needed for the next action. Confirm important facts against the current files and diff; treat summaries as pointers, not authority.
