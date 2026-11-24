# Locus designs

Choose the design relevant to the task and follow its source links. For setup, checks, and documentation maintenance, see [Development](../development.md).

| Design                                  | Scope                                                                           | Decision or review                                             | Implementation |
| --------------------------------------- | ------------------------------------------------------------------------------- | -------------------------------------------------------------- | -------------- |
| [Desktop architecture](architecture.md) | Tauri, Next.js, IPC, native window and diagnostics, and the independent website | Owner accepted the stack, package layout, and website boundary | Current        |
| [Storage](storage.md)                   | Registered PDFs, library schema, reading state, and portable drawings           | Owner accepted reference and identity decisions                | Current        |
| [Workbench](workbench.md)               | Pane state, commands, PDF rendering, and whiteboard interaction                 | Source contract                                                | Current        |
| [Configuration](configuration.md)       | Settings, shortcuts, themes, file formats, and recovery                         | Source contract                                                | Current        |
| [Linked notes](linked-notes.md)         | PDF markers, multiple drawings per document, and study continuity               | Owner accepted product constraints. Interfaces remain open.    | Planned        |

For versioning, builds, installed-app verification, and Debian distribution decisions, see [Releasing](../releasing.md).
