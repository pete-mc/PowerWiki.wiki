# Markdown differences

PowerWiki aims to render everything the built-in Azure DevOps Wiki renders, plus more. A few behaviours differ on purpose. **PowerWiki never rewrites a page just because you opened it**, and it changes stored Markdown on save in exactly one way: query tables (below).

## Things PowerWiki renders that the built-in wiki does not

| | In the built-in wiki |
|---|---|
| Newer Mermaid diagram types (architecture, block, kanban, sankey, XY chart and others from Mermaid 13) | May not render; the built-in wiki's Mermaid is older |
| GitHub-style callouts: `> [!NOTE]`, `[!TIP]`, `[!WARNING]` | Plain block quotes |
| Headings without a space (below) | A paragraph |
| Footnotes (`[^note]`) | Literal text |
| Ticking a task list item in the page view | Checkboxes changed by editing the page |
| A YouTube, Loom, Figma or Power BI link alone on a line | A link |

These degrade gracefully: a reader in the built-in wiki sees readable text, not broken markup.

## How 2.0's features appear in the built-in wiki

2.0 adds Azure Boards widgets, dashboards and anchored comments without a new page format. Each is ordinary Markdown that the built-in wiki shows in one of three ways.

### Hidden markers

PowerWiki keeps its options in places the built-in wiki renders as nothing.

**HTML comments in a page.** A `<!-- powerwiki: … -->` comment on the line directly above a query table tells PowerWiki to draw that query differently. The built-in wiki hides the comment and shows the query table.

| Marker | PowerWiki shows | The built-in wiki shows |
|---|---|---|
| `<!-- powerwiki: chart type=pie groupBy=System.State -->` | A pie or bar chart | The query table |
| `<!-- powerwiki: tree layout=list -->` (above a tree query) | A work item tree | The query as a tree grid |
| `<!-- powerwiki: tile title="Open bugs" warn=5 -->` | One figure, coloured at the thresholds | The query table |
| `<!-- powerwiki: table -->` | The query table | The query table |
| `<!-- powerwiki: dashboard columns=3 -->` … `<!-- powerwiki: end dashboard -->` | A grid of widgets and text tiles | Nothing; the content inside reads top to bottom |
| `<!-- powerwiki: pullrequests repo="Name" -->` above a link | The repository's pull requests | The link |

The comment must be alone on the line directly above what it describes: with a blank line in between it does nothing in either wiki. Never put options inside the `:::query-table` line, or the built-in wiki cannot read the query id. See [Work items and queries](Work-items-and-queries#falling-back-in-the-built-in-wiki) and [Dashboards](Dashboards).

**Link reference definitions in comments.** A comment on selected text ends with a line such as `[pw-anchor]: # "eyJ2Ijox…"`, and a suggested edit also has `[pw-suggestion]: # "…"`. These are Markdown *link reference definitions* that nothing refers to, which CommonMark renders as nothing. The built-in wiki shows the comment's quote, text and diff; it does not highlight the passage. See [Comments and suggestions](Comments-and-suggestions).

### Query tables

The built-in wiki reads and writes a query table as two lines:

```markdown
:::query-table 9a0fb95d-55b7-4fd3-af6b-30b8921ada61
:::
```

Earlier PowerWiki versions wrote it on one line, `::: query-table <id> :::`, which the built-in wiki cannot read: it shows "Error occurred in fetching query results" and leaves out the rest of the page.

**PowerWiki 2.0 converts the one-line form to the two-line form when you save a page.** That is the only change it makes to stored Markdown on its own initiative. It still renders both forms, never changes a page you only opened, and leaves code blocks and the rest of the page exactly as written. The MCP server's `create_page` and `update_page` do the same.

### What shows as plain text

Two PowerWiki-only shortcuts have no fallback, so the built-in wiki shows the line as written:

```markdown
::: query-chart 9a0fb95d-55b7-4fd3-af6b-30b8921ada61 type=pie groupBy=System.State :::
::: workitem-tree 1234 depth=2 :::
```

Use them when a page is read in PowerWiki, or when there is no saved query to fall back on (`::: workitem-tree` needs none). Otherwise prefer the comment forms above.

An embed link and a relative dashboard link also differ: an embed is just its link in the built-in wiki, and a dashboard link starting with `/` is taken there as a wiki page, so write dashboard links in full (`https://dev.azure.com/<organization>/<project>/_dashboards/dashboard/<id>`).

## Image size

The Azure DevOps [image-size syntax](https://learn.microsoft.com/en-us/azure/devops/project/wiki/markdown-guidance?view=azure-devops#image-size) is supported:

```markdown
![Image alt text](./image.png =500x250)
![Image alt text](./image.png =500x)
```

CommonMark expects a quoted title in that position, so a stock Markdown parser rejects the whole image and renders the author's Markdown as literal text. PowerWiki parses the suffix into width and height ahead of the built-in image rule, using the parser's own link helpers so bracket nesting and `<...>` destinations keep working.

Sizes survive the rich-text round trip and are honoured by the Word export. Images are capped at the column width, so an oversized value cannot break the layout.

## Headings without a space

CommonMark requires a space after the hashes, so `#Overview` is a literal paragraph in the built-in wiki. PowerWiki **also accepts the spaceless form** — `#Overview`, `###Release notes`, levels one to six — and renders it as the matching heading, with an anchor id and permalink.

**The one exception is a hash run followed immediately by a digit.** `#1234` stays an Azure Boards work item reference, because that shorthand is far more common in wiki text than a heading whose title starts with a number. Write `# 2024 roadmap` with the space when a heading really does begin with digits.

This is an intentional difference: a spaceless heading renders as a paragraph in the built-in wiki.

## Saving over someone else's change

The built-in wiki refuses a save over a newer version and leaves you to reapply your edit by hand. PowerWiki merges the two edits and shows the result before saving. What is stored is still one normal page edit. See [Editing pages](Editing-pages#saving).

## What PowerWiki will not do

It will not add syntax that cannot degrade gracefully when the same page is viewed in the standard Azure DevOps Wiki. That constraint is why badges, query tables, callouts, charts, trees and dashboards all read as ordinary Markdown when PowerWiki is not doing the rendering.
