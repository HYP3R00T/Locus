# Development

Run commands from the repository root unless stated otherwise. This guide owns shared development practices. For system boundaries, feature contracts, and decisions, use the [design index](designs/SITEMAP.md). Agent permissions are in [AGENTS.md](../AGENTS.md). Contribution and review rules are in [CONTRIBUTING.md](../CONTRIBUTING.md).

## Setup

Install Git, [Mise](https://mise.jdx.dev/getting-started.html), and the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/) for your operating system. On Debian, Ubuntu, or Pop!_OS, install the native development libraries:

```bash
sudo apt update
sudo apt install build-essential pkg-config libwebkit2gtk-4.1-dev libssl-dev \
  libxdo-dev libayatana-appindicator3-dev librsvg2-dev libdbus-1-dev
```

Activate Mise in your shell. Review its configuration before trusting it, then install the configured tools and locked app dependencies:

```bash
mise trust mise.toml
mise install
bash scripts/enter_project.sh
npm ci
```

The [entry script](../scripts/enter_project.sh) also runs on Mise shell entry. It can install Commitizen with uv when `cz` is missing and install or overwrite local Git hooks using Prek. `npm ci` replaces `node_modules` using the [app lockfile](../package-lock.json). The website has a [separate lockfile](../website/package-lock.json) and requires `npm --prefix website ci` only for site work.

[mise.toml](../mise.toml) declares tools and tasks. [mise.lock](../mise.lock) records tool resolutions, including Node's `lts` request. [rust-toolchain.toml](../rust-toolchain.toml) selects the stable Rust channel and the [Cargo lockfile](../packages/src-tauri/Cargo.lock) records crate dependencies. Keep the existing locks and review intentional toolchain and dependency updates.

## Daily commands

| Command            | Purpose                                                                                                  |
| ------------------ | -------------------------------------------------------------------------------------------------------- |
| `mise run dev`     | Developer starts the desktop app and its frontend on port 3000. Native operations can change study data. |
| `mise run lint`    | Applies safe Biome fixes and formats Rust. Inspect the resulting diff.                                   |
| `mise run build`   | Exports the frontend and builds a Debian installer. See [Releasing](releasing.md).                       |
| `mise run website` | Developer starts the independent Astro site.                                                             |

Tauri's desktop tasks run the official CLI from `packages/src-tauri/`. Tauri starts and builds the Next.js workspace through its configured hooks. Browser-only frontend access can display the interface. The native picker, file reads, and persistence require the desktop runtime.

### Development-server ownership

The developer starts, stops, and restarts development servers. Agents may check availability and use a developer-started instance. Agents must not launch a desktop, frontend, website, or temporary replacement server.

If the required environment is unavailable, report the limitation and ask the developer to run `mise run dev` or `mise run website`, as appropriate. Continue independent edits and checks while waiting. Resume dependent UI verification only after the developer confirms startup and availability is checked. An HTTP response alone establishes frontend availability. Verify the native window and operations when the task needs them.

If a restart is needed, report the reason and wait for the developer to restart and confirm. Production builds can share frontend output with development. Have the developer stop the server first or build in an isolated checkout.

## Checks

Run the checks relevant to the change. Type checks, tests, and builds may write generated output.

| Scope                      | Command                                                                                                                       |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Source lint and formatting | `npm exec -- biome check .`                                                                                                   |
| Frontend types             | `npm run typecheck --workspace @locus/nextjs`                                                                                 |
| Rust formatting            | In `packages/src-tauri/`, run `cargo fmt --all -- --check`.                                                                   |
| Rust lint and tests        | In `packages/src-tauri/`, run `cargo clippy --all-targets --locked -- -D warnings` and `cargo test --locked`.                 |
| Website                    | `npm --prefix website run check` and `npm --prefix website run build`                                                         |
| Markdown                   | `rumdl check AGENTS.md README.md docs` and check affected relative links and headings.                                        |
| Shell and TOML             | Use `shellcheck scripts/enter_project.sh` for the entry script and `tombi format --offline --check` with affected TOML paths. |

[Biome](../biome.json) checks supported files including Markdown and Astro. Astro's formatter is experimental in the configured version. Keep Astro type checks for site changes. [rumdl.toml](../rumdl.toml) configures Markdown lint. [Tombi](../tombi.toml) checks TOML formatting. Omit `--check` only to format files deliberately.

[Prek](../.pre-commit-config.yaml) runs repository hooks, including formatting and whitespace fixes. Use `prek run --all-files` for tracked files or `prek run --files` followed by paths to include new files. Commitizen checks commit messages. Inspect hook edits. The [Quality Gate](../.github/workflows/ci.yml) also checks frontend and Rust code and builds a debug executable. The [website workflow](../.github/workflows/website.yml) checks and builds the separate site.

For a Tauri contract change, verify Rust and the frontend consumer. Exercise affected picker, rendering, input, and save-recovery behavior in the developer-started desktop app as needed. Use existing, suitable study material. Report observed checks and platform limitations. An installed-app check requires installing and running the package.

## Developing a change

Work on a feature branch and preserve unrelated changes. Read the relevant design, source, and tests. Use existing commands and manifests. The frontend [component configuration](../packages/src-nextjs/components.json) defines its shadcn setup. For an authorized component addition, use the pinned workspace CLI, for example `npm run ui --workspace @locus/nextjs -- add button`.

The accepted tooling decisions are a small Mise task list, Node LTS with a recorded resolution, and developer-owned servers. This keeps daily entry points discoverable while package scripts and detailed checks stay in their owning configuration. The owner asked to “Stick with lts” and specified that “the dev server will be executed by the end user.” Verify configured hooks, the resolved toolchain, and the handoff if changing this workflow.

## Designs and documentation

Keep feature designs directly in [docs/designs/](designs/SITEMAP.md) under stable filenames. Update the owning design for ordinary changes. Write a separate design when a feature has independent requirements, consequential tradeoffs, or an unresolved interface. Record requirements, ownership, decisions and rationale, open questions, and verification criteria in that design. Link related decisions at their owning sections.

Record review, implementation, and verification separately in each design and its index entry. Mark a superseded design and link its replacement at the existing path. Put workflow-specific review instructions in the task that uses them.

Keep exact interfaces in source and configurations. Update affected designs and guides in the same change as implementation. Resolve disagreements by checking intent and implementation. Keep each prose paragraph on one source line, including list items, and preserve structural Markdown breaks. Public guides live in [website/](../website/README.md). Record completed user-visible changes in the [changelog](../CHANGELOG.md).
