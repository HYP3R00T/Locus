# Linked notes

**Status:** Planned. The owner accepted multiple independent drawings per PDF and an AI-free study core. The complete linked-note workflow has no recorded implementation approval or verification.

## Workflow

Read a PDF beside an Excalidraw drawing. Create a note where it belongs, then revisit the page and open the drawing from a marker. A reader can make several drawings for one PDF without defining chapters first. A study session represents a visit to the material. Starting a new visit keeps existing notes available.

Current PDFs and whiteboards already share the [workbench](workbench.md), with [stable material and drawing IDs](storage.md). A future link should resolve those identities while preserving the original PDF and the standard Excalidraw file. Page-level markers are a candidate for the first version. Precise anchors, pin schema, and study-session data remain open.

## Decisions

The owner rejected a single canvas per PDF (“I don't want one PDF and one whiteboard”). Separate drawings let readers take notes at different positions and reuse the existing portable format. Keep the association independent of names and paths. Changes to file location should continue to use the storage design's relinking boundary.

Independent study must work without AI. The owner said “let's not create an AI tutor, but we could create an AI assistant.” Optional assistance requires a separate design for selected context, provider boundaries, and user control. There is no selected provider or agent integration. Markdown note identity, configurable note roots, relocation, and cloud sync remain open.

## Planned verification

1. Open a PDF and create a drawing linked to its current page.
2. Create a second independent drawing for the same PDF.
3. Navigate away and use a marker to reopen the correct drawing.
4. Close and reopen Locus. Confirm the last reading position, links, and drawing contents survive.
5. Exercise drawing input with the intended tablet or mouse.
