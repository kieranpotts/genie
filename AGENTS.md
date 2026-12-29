# Genie

A hardened agent harness, built around the [Pi coding agent](https://pi.dev).

Each extension is a TypeScript module that hooks into Pi's lifecycle events or
registers tools, commands, or UI.

Extensions live under `src/extensions/<name>/`. They are never installed into a
host Pi instance. Rather, they are baked directly into the hardened container
image at build time by `COPY` lines in the Dockerfile.

Non-extension infrastructure for the secure local agent architecture lives under
`src/infrastructure/`.

> [!IMPORTANT]
> The capitalized words REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD,
> SHOULD NOT, OPTIONAL, and MAY are to be interpreted as described in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Tech stack

- **TypeScript**, run directly by Pi and by Node's native type stripping – no
  compile or bundling step. Type checking is a separate gate (`tsc --noEmit`).

- **Node.js 22.18+** for the tooling and the built-in test runner.

- **ESLint** with [**neostandard**](https://github.com/neostandard/neostandard)
  style rules.

- **Bash** for the `run/` scripts, with **ShellCheck** for static analysis.

- **Docker**, **Docker Compose**, and **LiteLLM** for the hardened
  infrastructure.

- The **pre-commit** framework for commit-message validation.

## Project structure

- **`src/extensions/<name>/index.ts`** — An extension's entry point, with a
  default-exported factory `(pi: ExtensionAPI) => void`. Helper modules
  (eg. `messages.ts`) sit alongside it and are imported with explicit `.ts`
  extensions.

- **`bin/genie`** — The host CLI. Parses arguments, then dispatches into
  `lib/fn/`.

- **`src/infrastructure/`** — Non-extension infrastructure for the secure local
  agent architecture (Docker, compose, model proxy, MCP server wiring).

- **`test/extensions/<name>/`** — Tests for the Node test runner, mirroring the
  `src/extensions/` layout (`*.test.ts`). Kept out of `src/` so the Dockerfile's
  `COPY` lines never ship them.

- **`run/`** — Dev scripts.

- **`tsconfig.json`** — TypeScript config for the `noEmit` type-check (NodeNext,
  strict, `.ts` import extensions allowed). Not a build config.

- **`lib/fn/`** — Shared shell library, sourced by `bin/genie` and
  `run/install`.

- **`lib/var/`** — Shared shell variables (ANSI codes, blanked when stderr is
  not a terminal).

- **`docs/`** — Requirements, design decisions, and trade-offs for the hardened
  harness.

- **`eslint.config.js`**, **`package.json`** — Lint configuration and the `npm`
  script aliases.

- **`.github/workflows/`** — CI workflows.

## Tools

- **`make install`** — Installs the host tooling. For the `--link` and
  `--uninstall` options, run `./run/install` directly. `--link` points the
  payload at the working tree instead of copying, for development.

- **`genie`** (or `./bin/genie` from a checkout) — Drives an agent inside the
  boundary.

- **`make startup`** — Open an interactive session from a checkout. A thin
  wrapper around `genie --tui`. It no longer tears the stack down on exit.

- **`make log`** — Tail the audit trail. A thin wrapper around `genie --logs`.
  To choose `audit`, `security`, or `all`, run `./run/log` directly.

- **`make lint`** — Lint with ESLint.

- **`make fix`** — Auto-fix lint problems with ESLint.

- **`make typecheck`** — Type-check with `tsc --noEmit`. To forward extra args,
  eg. `--watch`, run `./run/typecheck` directly.

- **`make test`** — Run the test suite. To forward extra args to `node --test`,
  eg. `--watch`, run `./run/test` directly.

- **`make check`** — Run the linter, then the type-check, then the tests. CI
  runs the same checks, and this is the command to run before committing.

- **`shellcheck bin/genie run/install run/startup run/log run/lint run/fix run/format run/test run/check run/typecheck lib/**/*.sh`**
  — Lint the shell scripts.

The `lint`, `fix`, `typecheck`, `test`, and `check` scripts are also exposed
as `npm run` aliases.

- **`make format`** — Format the Markdown files, in place. To format only some
  files, run `./run/format <file>...` directly.

## Rules

- MUST author each extension as a directory `src/extensions/<name>/` with an
  `index.ts` entry point that default-exports a factory function
  `(pi: ExtensionAPI) => void`.

- MUST import Pi's types from `@earendil-works/pi-coding-agent`, and import
  local helper modules with their explicit `.ts` extension. Both Pi and Node's
  type stripping require it.

- MUST add a `COPY` line to `src/infrastructure/pi-container/Dockerfile` to
  ship a new or updated extension inside the hardened image, or it will not
  reach the agent.

- MUST keep tests under `test/extensions/<name>/`, mirroring the
  `src/extensions/` layout, and never inside `src/`, so the Dockerfile's `COPY`
  lines never ship them.

- MUST keep non-extension infrastructure under `src/infrastructure/`.
  Infrastructure is not a Pi extension and is never `COPY`'d as one.

- MUST add any new path the installed CLI needs at runtime to the
  `payload_paths` allowlist in `lib/fn/install.sh`. That list is what gets
  installed. A file outside it exists in the repository and nowhere else, and
  the failure is a `genie` that works from a checkout and breaks once installed.

- MUST NOT let the security-critical launch flags migrate out of `start-pi`.
  `--no-builtin-tools`, `--model`, and the project-trust decision live inside
  the hardened image so no host-side caller can drop them. `bin/genie` chooses
  only the role (via `PI_MODEL`) and the prompt. A `pi` flag added on the host
  would be a control that a replaced command could silently remove.

- MUST keep every status and progress message on stderr (use the helpers in
  `lib/fn/statuses.sh`, never a bare `echo`). `genie`'s stdout is the agent's
  response, and a single stray `echo` corrupts it for every scripted caller.

- MUST give any `curl` against `LITELLM_HOST` an explicit `--connect-timeout`.
  That address is `agent-net`'s gateway and does not exist until compose creates
  the network, so the "nothing is up" case is unroutable rather than refused,
  and curl's default is to retry for about two minutes.

- MUST run `make check` and get a clean pass before committing. CI runs the same
  checks on every push and pull request. `check` includes `typecheck`, so the
  build must type-check as well as lint and test.

- SHOULD avoid `as never` / `as any` at the `registerTool` and event-handler
  seams. Where Pi's types expect a TypeBox `TSchema` but a plain JSON Schema is
  passed at runtime, an escape hatch is sometimes unavoidable. Keep it to the
  single seam, comment why, and never use it to silence a genuine type error
  in the surrounding logic.

- MUST conform to the neostandard style enforced by ESLint. Run `make fix`
  rather than formatting by hand.

- MUST keep the `run/` shell scripts strict (`set -euo pipefail`) and passing
  ShellCheck.

- SHOULD keep pure, testable logic in helper modules (eg. `messages.ts`) so it
  can be unit-tested without faking the `ExtensionAPI`.

- SHOULD write documentation prose as one line per paragraph, with no hard
  wrapping, and let the editor soft-wrap.

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores its contents.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as-and-when required for the task at hand.

- [**TS-32: Bash**](https://kieranpotts.com/standards/032/AGENTS.md)
- [**TS-36: ECMAScript (JavaScript/TypeScript)**](https://kieranpotts.com/standards/036/AGENTS.md)
- [**TS-58: Docker**](https://kieranpotts.com/standards/058/AGENTS.md)
- [**TS-60: GitHub Actions**](https://kieranpotts.com/standards/060/AGENTS.md)
