# Reading and rendering

PowerWiki renders pages through its own current Markdown pipeline rather than the renderer bundled inside Azure DevOps, which is the main reason to use it.

## Markdown

A current **CommonMark + GFM** pipeline: tables, task lists, strikethrough, footnotes, autolinks and the rest, plus:

- **`[[_TOC_]]`** — a table of contents for the page.
- **`[[_TOSP_]]`** — a table of subpages.
- **Heading permalinks** — hover a heading for an anchor that copies a shareable Azure DevOps link.
- **Copy button on every code block.**
- **Click-to-zoom images**, with a pan/zoom overlay.
- **Syntax highlighting** for fenced code blocks.

## Callouts

GitHub-style alerts render as coloured callouts:

```markdown
> [!NOTE]
> Useful information a reader should notice.

> [!TIP]
> Optional advice.

> [!WARNING]
> Something that needs care.
```

They remain readable as ordinary block quotes in the built-in wiki.

## Mermaid

Both the fenced form and the Azure DevOps `::: mermaid` form work:

````markdown
```mermaid
flowchart LR
  A[Edit page] --> B{Save?}
  B -->|Yes| C[Commit to wiki repo]
```
````

PowerWiki bundles Mermaid 13. Everything it supports is available, including the newer diagram types the built-in wiki cannot render: flowchart, sequence, class, state, entity relationship, user journey, Gantt, pie, quadrant, mindmap, timeline, Git graph, **architecture**, **block**, **kanban**, **sankey**, **XY chart** and requirement diagrams.

Each diagram gets a toolbar on hover:

- **fit-to-screen pan and zoom** in a fullscreen viewer,
- **SVG and PNG export**.

Diagrams re-render in the matching Mermaid light or dark theme when Azure DevOps raises a theme change — see [Theming](Theming).

## Maths

LaTeX via KaTeX, inline and display:

```markdown
Inline $E = mc^2$, and display:

$$\int_0^\infty e^{-x}\,dx = 1$$
```

Equations become **native, editable Word maths** in a Word export, not pictures.

## Task lists

`- [ ]` and `- [x]` items are checkboxes you can tick in the page view; each tick saves the page. See [Editing pages](Editing-pages#task-lists).

## Embeds

*New in 2.0.* A bare link on a line of its own to one of these services shows as an embedded frame, with an **Open original** link beneath:

| Service | Links that embed |
|---|---|
| YouTube | `youtube.com/watch?v=…`, `youtu.be/…`, `youtube.com/shorts/…` (played from `youtube-nocookie.com`) |
| Loom | `loom.com/share/…` |
| Figma | `figma.com/file/…`, `/design/…`, `/proto/…`, `/board/…` |
| Power BI | report links in `app.powerbi.com`, through Power BI's own secure embed |

- Only a bare link embeds: a link with its own text, or a URL inside a sentence, stays a link.
- The page stores only the link, so the built-in wiki shows a link.
- **Power BI asks each viewer to sign in**, and shows only what their own Power BI permissions allow. PowerWiki passes no tokens.
- Frames are sandboxed, load lazily, and are allowed only for those services; any other `<iframe>` in a page is removed.
- The editor's preview, Word and PDF exports, and VS Code show the link instead of the frame. The page view cannot make a frame full screen; **Open original** opens the service in a new tab.

## Azure Boards content

`#1234` renders as a work item badge, and a two-line `:::query-table <id>` / `:::` embeds live query results. *New in 2.0:* query charts, work item trees and [dashboards](Dashboards). See [Work items and queries](Work-items-and-queries).

## On a phone

The narrow layout enlarges text, adds **On this page**, shows wide tables as cards and opens diagrams full screen with pinch zoom. See [Using PowerWiki on a phone](Using-PowerWiki-on-a-phone).

## Page byline

Each page shows who last edited it and when, read from the wiki repository's Git history. This is what the `vso.code` scope is for.

## Safety

Rendered HTML is sanitised before it is inserted. Search snippets and page names are rendered as text nodes rather than markup, so wiki content — which any contributor can write — can never inject script into the page.
