# Workbench

**Status:** Current contract. Native PDF scrolling was exercised on the affected Linux development machine. Installed and cross-platform results are separate.

## Panes and commands

The [layout model](../../packages/src-nextjs/lib/study-layout.ts) allows two columns with up to two rows each. Explicit splits create empty panes. A normal material selection targets the active pane. Modifier-click targets the secondary column or, with Shift, the secondary row according to the Layout preferences. Dragging a material to a pane edge can split the layout. The title-bar map focuses panes and supports drag-to-swap. PDFs can have independent views in multiple panes. An already-open whiteboard is focused or moved, preserving one live editor per drawing.

Workspace sessions remember open materials, active pane, split proportions, individual PDF positions, and expanded folders. Zoom reopens in fit-to-width. Missing and removed materials leave empty slots. Only the active PDF pane updates the separate resume position. Normal closing flushes pending session and drawing writes, and a failure keeps the window open for retry. See [Storage](storage.md).

The material header's Add PDF uses the active folder and New whiteboard uses the current workspace. The [command registry](../../packages/src-nextjs/lib/workbench.ts) defines stable IDs, defaults, scopes, and conflict rules. The [provider](../../packages/src-nextjs/components/workbench/workbench-provider.tsx) dispatches shortcuts and palette actions. Toolbars use the same handlers and availability checks.

## Keyboard scopes

Global actions are application-wide. PDF actions target the active, loaded reader. Whiteboard actions target the active board. Shortcut overrides can coexist across disjoint scopes and conflicts are rejected across overlapping ones. Global printable commands require a modifier or function key. Text inputs retain native handling except explicit palette, close-pane, and canvas-control shortcuts. Keyboard composition is ignored.

`Mod` is Control on Linux and Windows and Command on macOS. `Mod+W` dismisses the palette or Preferences first, then in the study area closes the active pane. The last pane becomes empty. `Mod+H` toggles active whiteboard controls. Use the registry for the current default list and [Configuration](configuration.md) for overrides and migration.

## Startup and PDF rendering

The startup overlay covers the workspace until configuration and metadata load, restored PDFs render the visible page at its fitted scale, and initial whiteboard scenes and fonts are ready. Resizing or zooming invalidates early readiness. Errors and password prompts release their pane's gate. After ten seconds, Show workspace lets the reader bypass a stall. Reduced motion disables the spinner and fade. See [native diagnostics](architecture.md#window-state-and-local-diagnostics).

The [client-only reader](../../packages/src-nextjs/components/workspace/pdf-reader-content.tsx) uses React-PDF over PDF.js and reads registered PDFs through the native range transport. The worker and assets come from the same PDF.js version. The viewer keeps geometry for the whole document and mounts nearby canvas, text, and annotation layers. [Page geometry](../../packages/src-nextjs/lib/pdf-layout.ts) preserves page and fractional offsets while unknown page dimensions are replaced by measurements.

The native scroll container supplies full document dimensions. Nearby pages paint inside a viewport-sized sticky surface to avoid moving a book-sized paint layer through WebKit. The scrollbar reserves a vertical lane for stable fitting. Fit-to-width suppresses transient horizontal overflow. Fit-to-height and fixed zoom allow horizontal scrolling. Resize and wheel zoom preview the existing layers, then redraw at the settled scale. Each canvas has a 16-megapixel budget and uses a software-backed context on WebKit via `willReadFrequently`. App-wide WebKitGTK defaults remain in place because forcing the DMA-BUF override made whiteboard drawing lag in desktop testing.

## PDF links and wheel zoom

Internal annotation links scroll in the same PDF pane and retain zoom, including when the destination page is unmounted. External HTTP, HTTPS, email, and telephone links use Tauri's URL-opening capability. Ctrl+scroll zooms around the pointer from 25% to 500%, leaving fit mode. Ordinary scrolling remains native. The page field uses physical page numbers. Password entry is session-local.

## Whiteboards

A board loads lazily and a failed load offers retry without opening a blank editable canvas. Pending saves and file semantics are in [Storage](storage.md). Controls start hidden unless the opening preference is enabled. The title-bar control and shortcut toggle only the current editor and closing controls dismisses its menus. Reopening applies the saved default. One scoped CSS adapter handles the desktop and compact Excalidraw layouts. Review its selectors and the stroke palette when upgrading Excalidraw.

The canvas background follows the app theme on screen. Saved paper color and strokes are preserved, and built-in image exports use transparent paper. Each newly opened board selects the freehand pen and configured ink and width. Tools remain local to that editor.

## Preferences and feedback

[Settings metadata](../../packages/src-nextjs/lib/settings.ts) drives categories, search, and the Modified filter. Preference and shortcut changes use [native configuration](configuration.md) validation and persistence. The theme picker previews navigation without writing preferences. Commit saves the selection, and cancelling restores the saved appearance. Shortcut editing supports unassigning or resetting to defaults.

Operation failures use a persistent, dismissible toast or the relevant inline recovery surface. Informational notices follow the configured duration. The notification provider deduplicates notices, and autosaves do not emit routine success toasts.

## Verification

Check panes, shortcuts, restore paths, startup readiness, input devices, and close/save recovery in the desktop app as affected. For PDF changes, exercise scrolling, zoom, links, and text selection with representative documents. The viewport-sized PDF surface fixed previously alternating sharpness on the tested Linux development system. Verify installed builds, paint-time effects, and other operating systems separately. Frontend lint and type checks cover code and interface shape.
