# Desktop architecture

**Status:** Current implementation. The owner accepted Tauri with Next.js and the sibling package layout. Platform verification is recorded separately.

## Responsibilities

| Area                                            | Role                                                                                               |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| [Desktop frontend](../../packages/src-nextjs/)  | React interface, pane and command state, React-PDF, Excalidraw, and typed native command consumers |
| [Native application](../../packages/src-tauri/) | Desktop window, native picker, validated file reads, configuration, and persistence                |
| [Public website](../../website/README.md)       | Independent Astro site for public guidance, plans, and the root changelog                          |
| [Development tooling](../development.md)        | Shared Mise tasks, hooks, and verification                                                         |

The installed WebView loads the Next.js static export. Request-time SSR, Server Actions, and API routes are outside the desktop runtime. The [Next configuration](../../packages/src-nextjs/next.config.ts) exports the assets, and the [Tauri configuration](../../packages/src-tauri/tauri.conf.json) owns the development URL, hooks, bundle path, and CSP. The [asset preparation script](../../packages/src-nextjs/scripts/prepare-assets.mjs) copies the PDF.js worker, decoding assets and fonts, and Excalidraw fonts for local use.

The website has its own npm package and lockfile. Its changelog page renders [CHANGELOG.md](../../CHANGELOG.md) directly. Preserve the supplied template's layout and Tailwind theme for routine content changes. The [website README](../../website/README.md) maps its source and commands.

## Native boundary

The frontend invokes [Tauri handlers](../../packages/src-tauri/src/lib.rs) via the [library](../../packages/src-nextjs/lib/library.ts), [drawing](../../packages/src-nextjs/lib/drawings.ts), and [configuration](../../packages/src-nextjs/lib/configuration.ts) consumers. Keep names, serialized fields, IDs, units, and errors aligned. Rust dispatches blocking file and database work away from the async command runtime. Keep [window capabilities](../../packages/src-tauri/capabilities/) scoped to the operations the application needs.

Rust owns [storage](storage.md) and [configuration](configuration.md). Registered IDs delimit native reads. The frontend owns [workbench](workbench.md) interaction and queues drawing saves. The browser can show the shell but has no library backend.

## Window state and local diagnostics

The Window State plugin restores size and maximized state after normal exit. It also restores position on Windows, macOS, and X11. Position is excluded on Linux sessions advertising Wayland. Visibility, decorations, and fullscreen are excluded. Tauri stores `.window-state.json` in its app-config directory. Open panes and reading positions are persisted separately.

The native Log plugin writes Info, Warn, and Error entries to the terminal and Tauri's app-log directory. On Linux, the default path is `~/.local/share/dev.hyperoot.locus/logs/Locus.log`. The limit is 1 MB per file with two archives plus the active log. Logs use generic operation failures and exclude study contents, IDs, paths, and raw errors. Frontend console output stays local to the WebView and no diagnostics are uploaded.

[startup_mark](../../packages/src-tauri/src/startup.rs) accepts fixed phases, anonymous pane slots, a random navigation ID, and bounded timing values. The [frontend collector](../../packages/src-nextjs/lib/startup-timing.ts) deduplicates markers, stops after reveal, and does nothing in the browser preview. Compare actual launches by boot ID. `webview_ms` starts at navigation and `native_ms` starts at native application initialization. Separate cold development-route compilation from warm launches and installed-build performance.

## Decisions

The owner requested Tauri and Next.js together and approved the sibling package layout. Static export gives the desktop app a web UI with Rust-owned native operations. The tradeoff is that server-only Next.js features cannot run in the installed app, and export paths, CSP, and IPC must be kept aligned.

The owner approved moving Astro to `website/` with developer Markdown kept in `docs/`, and asked to retain the supplied site's structure and Tailwind theme. Separate dependencies and workflows keep site changes out of the desktop bundle. The site and developer docs remain separate entry points for their readers.

## Verification

For bridge changes, check the Rust producer and frontend consumers. For export or CSP changes, verify the exported assets and native launch. For window-state edits, resize, maximize, close normally, and reopen on the relevant platform. For startup changes, compare measured launches and verify no study details enter logs. Prior static export and native bundling succeeded. See [Releasing](../releasing.md) for the separate installed-app test.
