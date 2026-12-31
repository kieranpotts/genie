# Plan

## Revisit: microVM isolation

`docs/solution.md` evaluates **Gondolin** (a local Linux micro-VM extension for
Pi) as the middle of three containerization patterns Pi's own docs describe, and
rejects it in favor of plain Docker plus a host-side model proxy — see
"Containerized Pi instance" in
[docs/solution.md](./docs/solution.md#containerized-pi-instance). The rejection
reasoning is narrower than a full comparison: Gondolin only routes built-in tool
_execution_ into the VM, while Pi's own process, config, and credentials stay on
the host, which is why it was judged a narrower boundary than the Docker + proxy
combination actually built.

Revisit this decision against:

- <https://www.docker.com/blog/why-microvms-the-architecture-behind-docker-sandboxes/>

Worth checking when revisiting: whether Docker's own microVM sandbox
architecture (as opposed to Gondolin specifically) closes the credential-
isolation gap noted in `docs/solution.md`, and how it compares to the
gVisor/VM-based isolation noted as "not required for local dev" but worth
reconsidering "if running untrusted agent extensions or in a multi-user
environment."

## Support the agent skills

A review of my [skills](https://github.com/kieranpotts/skills) collection
against this harness found gaps that stop some skills from working here, or make
them work less well. The items below close those gaps. The review itself is in
that repository's `REPORT.md`.

Any item that adds a tool also needs the `--tools` list in `compose.yaml`, the
tool table in `docs/solution.md`, and the tool-surface check in
`src/infrastructure/README.md` to be updated. The gateway silently ignores a
name in `--tools` that matches nothing, so the surface check is what proves a
tool is there.

### Add a hardened grep tool

`search_files` matches file names only, so the agent can't find text without
reading files one at a time. Most of the skills expect a content search.

The upstream filesystem server has no content search as of 2.6.0, so this needs
a second MCP server or one of our own. It should:

- Run behind the MCP gateway, not in Pi's process, and search only the allowed
  directories.
- Cap the number of matches, the line length, and the run time.
  `directory_tree` was left out because its output is unbounded.
- Skip secret files itself. `secret-sentry` blocks calls by the path they name,
  so a search of a whole directory would return lines from `.env` or `*.pem`
  files without being blocked. Redaction of results catches only the key formats
  it recognizes.
- Return line numbers with each match.

### Add a `delete_file` tool

The agent can create and move files, but not remove them.

- Re-pin the `mcp/filesystem` image in `catalog.yaml`. The pinned version is
  documented as having no delete tool. Version 2.6.0 of the server has one.
- Pass `--allow-unconfirmed-delete` to the server. By default it asks the client
  to confirm each deletion, and refuses if the client can't be asked. Our
  `mcp-client` doesn't declare that capability.
- Expose `delete_file` only. Leave out `delete_directory` unless a need for it
  appears.
- Re-check the rest of the tool surface after re-pinning, because the newer
  version also changes other tools.

### Mount multiple directories into one workspace

Many of the skills read from or write to a store, such as specs, designs, plans,
or risks, that can live in a different repository from the code. With only
`PROJECT_PATH` mounted, the agent can't reach it.

This reverses a stated requirement. "One project per stack" in
[docs/requirements.md](./docs/requirements.md) calls the single directory "a
requirement, not a limitation I have yet to lift". Revise it first, and decide
what replaces it. One option is one _workspace_ per stack: a fixed set of
directories, chosen by the caller at startup, that the agent can't change.

To work out:

- The layout. Mounting each directory below `/workspace` keeps one allowed
  directory and one boundary to test. Separate top-level paths would each have
  to be passed to the server.
- Read-only or read-write access for each directory, enforced by the mount.
- The volumes. `ensure_project_volume` manages a single volume, and
  `catalog.yaml` names it in full. Each extra directory needs the same handling,
  because Docker silently creates an empty volume when a name is wrong.
- The checks in `resolve_project`, which refuse `/` and `$HOME`. They must apply
  to every directory.

### Mount an optional `/tmp` exchange directory

`/workspace` stays required. `/tmp` is an optional second mount for exchanging
temporary files with the caller: inputs such as a diff, a log, or an issue, and
outputs that aren't part of the workspace, such as a review's findings.

It also avoids passing large inputs in the prompt, which goes in as a single
command-line argument. Linux limits that to 128 KiB.

- The Pi container already has a private `tmpfs` at `/tmp`, which the MCP server
  can't see. The exchange directory must be mounted in the MCP server's
  container and added to its allowed directories.
- Use a separate host directory for each run, never the host's own `/tmp`.
- Build this on the same mechanism as the multiple directories above.

### Add a way to get line numbers

`read_file` returns plain text, so the agent has to count lines itself to cite
one. Skills that report a file and line, such as `review`, `triage`, `audit`,
and `reverse`, can't do so reliably.

The grep tool covers lines that match a search. For the rest, either add a
numbered read tool, or have `mcp-client` number the output of `read_file`. A
separate tool looks safer, because numbers in ordinary reads could be copied
into the text passed to `edit_file` or `write_file`.

### Allow hidden files that are safe

`SENSITIVE_PATTERNS` in `src/extensions/secret-sentry/sensitive-files.ts` blocks
some files that aren't normally secret. Consider allowing:

- Environment templates: `.env.example`, `.env.sample`, `.env.template`, and
  `.env.dist`. These are the documentation for a project's configuration.
- Public keys: `id_*.pub`.

Allow exact names rather than loosening the patterns, so that `.env.local` and
`.env.production` stay blocked. Redaction still applies to the contents of
allowed files. The tests currently assert that `id_ed25519.pub` is blocked. The
grep tool must follow the same list.

### Inject skills into the container

The image contains no skills, and there is no supported way to supply them.
Project skills don't load either, because `PI_PROJECT_TRUST=deny` blocks them,
and `approve` would also run the project's own extensions.

A configuration option could mount the user's skills directory, read-only, at
the user level in the container: `~/.agents/skills` or `~/.pi/agent/skills`. Pi
loads both regardless of project trust. Mounting is only part of the work:

- **Advertising the skills.** Pi lists skills in the system prompt only when a
  tool named exactly `read` is active. Ours is `mcp_read_file`, so the model
  would never learn that the skills exist. Only an explicit `/skill:<name>`
  would work. An extension can add the list, using the `before_agent_start`
  hook.
- **Bundled assets.** Some skills include templates and reference files, which
  the agent reads through the MCP server. The same directory must therefore be
  mounted there too, at the same path and read-only, and added to the allowed
  directories.
- **Symlinks.** Skills installed with `--symlinks` point outside the mounted
  directory, so they won't resolve. Require copies, or resolve the links first.
- **Trust.** Skills are instructions the agent will follow. Load them only from
  a directory the user configured, never from the project by default.

### Fix the working directory and load `AGENTS.md`

Headless runs start in `/home/pi`, the image's `WORKDIR`. Pi looks for
`AGENTS.md` in the working directory and its parents, so the project's file in
`/workspace` is never loaded. Interactive sessions are unaffected, because
`.bashrc` changes to `/workspace` first.

- Change to `/workspace` in `start-pi`, so both modes behave the same and no
  host-side caller can miss it.
- Keep the fallback that `.bashrc` has for when no project is mounted.
- Correct the comments in `compose.yaml` and `.bashrc`, and the matching text in
  `src/infrastructure/README.md`. They say that Pi runs in `/home/pi`, or that
  the working directory has no bearing on the agent.
- Verify with a headless run that the agent can state a rule found only in the
  project's `AGENTS.md`.
- With multiple directories, decide which `AGENTS.md` files load. Pi won't find
  those in sibling or child directories by itself.

### Tell the agent today's date

Pi doesn't put the date in its system prompt, and the agent has no tool to look
it up. Skills that write dated documents, such as `decide`, `probe`, `refine`,
`specify`, and `validate`, have to ask for it or guess.

- Add the date in `start-pi`, with Pi's `--append-system-prompt` option, so that
  every run gets it.
- Use the caller's time zone. The container's clock is probably set to UTC, so
  its date can be a day out.

### Let the caller choose which programs the agent can run

The agent can't run anything, so it can't run tests, builds, or linters. That
rules out seven skills: `code`, `fix`, `refactor`, `test`, `diagnose`, `spike`,
and `teach`. It also limits `validate`, which should use the software.

The caller lists the programs that the agent can run, by name. The agent chooses
the arguments. `diagnose` and `spike` need that freedom, because each experiment
depends on the result of the last one. There is a default list, which the caller
can add to, replace, or empty.

An earlier version had an `audited-tools` extension with a command allowlist. It
was removed because it ran in the agent's own process, and an allowed
interpreter could get around it. The design deferred at the time was a separate
MCP server for execution, to be built once a real task needed it. These skills
are that task. The notes are in `TODO.md`, since deleted, and can be read with
`git show c4a1490^:TODO.md`.

**The list is not the security boundary.** Many ordinary programs can start
others, such as `find -exec`, `make`, and `node -e`, and the agent can write the
scripts that they run. Assume that the agent can run any program in the
container. The list keeps a well-behaved agent on task, and makes the logs
easier to read. The container has to limit the damage.

- **Default list.** A starting point, to be tested against the skills:
  - Reading and comparing: `ls`, `cat`, `head`, `tail`, `wc`, `file`, `stat`,
    `find`, `grep`, `rg`, `diff`, `sort`, `uniq`, `cut`, `sed`, `awk`, and `jq`.
  - Building and testing: `make`, `bash`, `node`, `npm`, `npx`, `python3`, and
    `pytest`, where the image has them.
  - Left out: `git`, because the caller handles version control, and network
    clients such as `curl` and `ssh`.
- **Programs that the caller adds.** Anything in the image can be listed, such
  as Playwright. That would let `test` and `validate` use a web application, if
  the image includes a browser.
- **Shell syntax.** Decide whether a call is a program with a list of arguments,
  or a shell command line. Pipes and redirection need the second. Checking only
  the first word of a command line isn't enough, because `ls; other` passes.
- **Configuration.** Keep it on the host, outside the workspace, so the agent
  can't edit it. The stack stays up between runs, so work out how one run's list
  replaces the last one's.
- **Isolation.** Run commands in their own container, behind the MCP gateway,
  with no route to other hosts, no credentials, and no Docker socket. Allow
  connections within the container, so a test can reach a local server. Set
  limits on time, memory, processes, and output. Log every call.
- **Long-running programs.** Testing a web application needs a server that keeps
  running between calls. Decide how the agent starts and stops one, and stop
  everything at the end of the run.
- **Toolchain.** Each project needs its own runtime, so the caller also has to
  supply the image. With no network, dependencies must be installed beforehand.
- **Screenshots.** Running a browser isn't enough to judge how a page looks. See
  [Let the agent view images](#let-the-agent-view-images).
- **Files.** The earlier design had no project mount, but tests need one. Decide
  whether commands get the real workspace or a disposable copy. With a copy,
  formatters and code generators can't save their changes.
- **Secrets.** A command can read any file it can see, which bypasses the
  filename checks in `secret-sentry`. Hide secret files from this container.
- **Git.** Hide `.git` or mount it read-only. Otherwise, a command could add a
  hook that later runs on the host.

This also reverses the "no execution of any kind" decision in
[docs/solution.md](./docs/solution.md), which needs revising first.

The grep tool above is still needed. A run may have no programs enabled, and the
grep tool has to skip secret files, where the `grep` program doesn't.

### Let the agent view images

The `test` and `validate` skills should judge how software looks, as well as
what it does. Without images, the agent can check a page's text and structure,
but can miss overlapping content, missing styles, or an unreadable chart.

An image would currently be lost at three points: no tool returns one,
`mcp-client` discards it, and Pi treats every model as text-only.

Test the model route first, because the rest depends on it. Send an image
through LiteLLM to a vision model, with streaming and tools turned on.
`litellm.config.yaml` warns that tool calls can fail silently in that mode, and
images haven't been tried.

- **Tool.** None of the 11 tools in the pinned `mcp/filesystem` image returns an
  image. Newer versions are thought to have `read_media_file`. Confirm that when
  re-pinning for `delete_file`, then add it to `--tools`. If it isn't there,
  this needs a tool of our own.
- **MCP client.** `flattenContent` in `tool-mapping.ts` replaces an image with
  `[image content omitted]`, and `index.ts` returns only text. Pass through PNG
  and JPEG images, up to a size limit. Keep the placeholder for everything else,
  and say why an image was refused. Update the test that expects the
  placeholder.
- **Model.** Pi assumes that a model accepts only text unless its entry in
  `models.json` has `"input": ["text", "image"]`. Add a separate role, such as
  `visual-tester`, with its own LiteLLM route to a model that supports both
  images and tools. `kimi-k2.7-code:cloud` reports both. Set a context window
  that leaves room for images.
- **Pi's version.** Pi's image handling was read in 0.75.5, not in the pinned
  0.82.0. There, an image sent to a text-only model is replaced with a note that
  it was omitted. Confirm that this still holds.
- **Taking screenshots.** This needs the item above, with Playwright and a
  browser in the command container. Save screenshots to the `/tmp` exchange
  directory, mounted in both the command and MCP server containers. If commands
  run on a disposable copy of the project, the MCP server can't see files saved
  there.
- **Secrets.** `secret-sentry` can't redact text inside an image, so a secret
  shown on screen goes straight to the model, and off the host if the model is
  cloud-backed. Use only test data and dummy credentials in the command
  container.
- **Untrusted input.** Text in an image can contain instructions written for the
  agent, just as a file can.

The first four items are useful without a browser, because the agent could then
judge screenshots that the caller supplies.

### Add hardened web access

The `research` skill needs to search the web and read pages. Other skills, such
as `decide` and `test`, use the web if they can. Genie has no web tools, and no
network route for the agent.

The main risk is a leak. The agent reads private files, and a web page can
contain instructions written for it. If it can also choose a URL, it can send
what it has read to anyone, in the URL itself. Reading only, with no uploads,
doesn't prevent that.

- **Tools.** Two are enough: one to search, and one to fetch a page as text. Run
  them in their own container behind the MCP gateway. It is the only one with a
  route to the internet, and it can't see the workspace.
- **Off by default.** The caller turns it on for a run that needs it.
- **Destinations.** The caller lists the domains that can be fetched. For open
  research, where the domains aren't known, choose between:
  - fetching only URLs that the search tool returned in the same run;
  - having a person approve each new domain; and
  - running without the private workspace, so there is nothing to leak.
- **Requests.** Allow only `GET` over HTTPS, with no cookies, credentials, or
  headers chosen by the agent. Limit the length of URLs and search queries, and
  refuse any that contain something that looks like a secret.
- **Internal addresses.** Refuse private, loopback, link-local, and cloud
  metadata addresses. Check the address after the name is resolved, and again
  for every redirect. Otherwise, the agent could reach the model proxy or the
  local network.
- **Responses.** Limit the size, time, and number of requests. Convert pages to
  plain text, and drop hidden content. Mark the result as untrusted. This helps,
  but doesn't make a page safe to obey.
- **Search provider.** Its API key stays in the search container or the host
  proxy. The agent never sees it.
- **Logging.** Record every query and URL. These are what show a leak.
- **Separation from commands.** The container that runs commands still has no
  network. A run that needs both should be split into two.

This reverses the "no web fetch" decision in
[docs/solution.md](./docs/solution.md), which needs revising first.

### Add built-in commands that map to the skills

_The design is still to be worked out. This is a note to come back to it._

Genie should have a command for each skill, such as `genie code` or
`genie review`. The command does the preparation that a caller would otherwise
have to script. For example, it would enable the project's test and build
commands for the skills that need them.

What a command might do:

- Load the skill, and collect its inputs, such as a diff, a log, or an issue.
- Mount the stores that the skill reads and writes.
- Turn on only the programs and web access that the skill needs.
- Read the result. Every non-interactive skill reports `Status: complete` or
  `Status: aborted` on the first line. Genie could turn that into its exit code,
  and treat a missing status as a failure.
- Check the result, and hand it back for a person or a script to commit.

Questions to settle:

- How does Genie know each project's test and build commands? The project could
  declare them, but the agent can edit files in the project.
- Where does each skill's list of needs live: in Genie, or in the skill? The
  `compatibility` field in `SKILL.md` lists tools, but isn't reliable enough
  yet.
- How does this fit with the TODO at the top of this file, about dropping the
  command-line interface?

### Integrate the skills' pipeline tools

_This will happen eventually. How is still to be decided._

The skills repository has scripts in
[`pipeline/`](https://github.com/kieranpotts/skills/tree/latest/dev/pipeline)
that do the fixed steps around six skills: `commit`, `fix`, `logchanges`,
`resolve`, `review`, and `triage`. They collect inputs, check outputs, and
deliver results, such as by making a commit or posting a review. For now, the
caller runs them by hand, before and after the agent. Bring them into Genie, so
that one tool runs the whole sequence.

The built-in commands above are the likely place for them.

Questions to settle:

- Does Genie bundle the scripts, call them from a clone of the skills
  repository, or replace them? Some of them share a schema with their skill, so
  the two have to stay in step.
- Where do they run? They need Git, and some need credentials for GitHub. The
  agent must have neither, so they probably stay on the host, outside the
  container.
- Which steps need a person's approval? Making a commit, posting a review, and
  updating an issue all have effects outside the run.
- How do they exchange files with the agent? They already write to and read from
  a directory for each run, which suits the
  [`/tmp` exchange directory](#mount-an-optional-tmp-exchange-directory).

## Protect the project's files

The same review found two ways the agent could cause harm with the tools it
already has.

### Stop the agent writing to `.git`

Nothing in this harness refuses a write to `.git`. If the MCP server allows it
too, the agent could add a hook or change the Git configuration, and the host
would run it the next time someone uses Git in the project. That would be a way
out of the container.

- Test it first: ask the agent to create a harmless file in `.git/hooks`. The
  result decides how urgent this is.
- Enforce the rule outside Pi's process, for example by mounting `.git`
  read-only in the MCP server's container. A check in `secret-sentry` is a
  useful second layer, but isn't a boundary.
- Cover `.git` as a file too. In a worktree it is a pointer to the real Git
  directory, and the agent could point it at one of its own.
- Cover every mounted directory, and any repositories nested inside them.

### Stop redacted placeholders being saved

`secret-sentry` replaces anything that looks like a secret with a placeholder,
such as `[redacted: github-token]`, before the agent sees a file. If the agent
then rewrites the whole file with `write_file`, it saves the placeholder over
the real value.

- Refuse a `write_file` or `edit_file` call whose new text contains a
  placeholder. The `tool_call` hook in `secret-sentry` already sees every call.
- Say why in the refusal, and tell the agent to use `edit_file` on only the
  lines it needs to change.
- Match only the rule names that `redaction.ts` uses. Some files contain the
  placeholder legitimately, including this project's own docs, so decide whether
  they need an exception.
