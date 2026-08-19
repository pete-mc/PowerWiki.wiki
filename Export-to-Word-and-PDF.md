# Export to Word and PDF

**Export…** in the page menu produces a document from one page, or from any set of pages you choose and order.

## Word (.docx)

- Markdown headings become **real Word heading styles**, so the navigation pane and a generated table of contents work.
- Equations become **native, editable Word maths** (OMML), not images.
- Mermaid diagrams render as crisp images.
- Tables, images, embedded HTML and query-table results all come across.
- draw.io diagrams drop in like any other image.

Word exports can use **your own corporate template** — see [Word export templates](Word-export-templates).

## PDF

Full-fidelity print with selectable text. PDF export works by rendering the document and printing it, so it is offered only where a print pipeline exists — it is hidden in VS Code rather than shown and doing nothing.

## Multiple pages

Choose **Multiple pages** to pick pages from a tree, then order them. They are combined into one document with page-title headings and page breaks.

## One technical note

The Word path rasterises each diagram through a canvas, so Mermaid is rendered with plain SVG text labels for export. An SVG containing a `<foreignObject>` — Mermaid's default HTML labels — taints the canvas and cannot be turned into an image at all. PDF and print embed the SVG directly and keep the HTML labels.
