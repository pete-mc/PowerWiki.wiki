# Dashboards

*New in 2.0.* A wiki page can be a dashboard: a grid of query tiles, charts, work item trees, query tables and pull request lists, with your own Markdown between them. Readers of the built-in wiki still see the data, as query tables and links.

Azure DevOps dashboards themselves cannot be embedded (their pages refuse to load in a frame), and reading their definitions would need scopes PowerWiki does not request. So the widgets are PowerWiki's own, built from saved queries and repositories.

The quickest start is the slash command **Insert dashboard** in the editor.

## An example

```markdown
## Sprint 42

<!-- powerwiki: dashboard columns=3 -->
<!-- powerwiki: tile title="Open bugs" warn=5 alert=10 -->
:::query-table 23e3e0e7-ce7f-4999-b313-2009a368c463
:::

<!-- powerwiki: chart type=pie groupBy=System.State span=2 -->
:::query-table 23e3e0e7-ce7f-4999-b313-2009a368c463
:::

The sprint ends on Friday. This paragraph is a text tile.

<!-- powerwiki: pullrequests repo="PowerWiki" status=active top=5 -->
[Pull requests in PowerWiki](https://dev.azure.com/contoso/Project/_git/PowerWiki/pullrequests)
<!-- powerwiki: end dashboard -->

https://dev.azure.com/contoso/Project/_dashboards/dashboard/6c1b5f3a-2d4e-4f7a-9b8c-0d1e2f3a4b5c
```

## The grid

`<!-- powerwiki: dashboard columns=N -->` on its own line, at the top level of the page, starts a grid of 1 to 4 columns (2 if left out). It runs until:

- `<!-- powerwiki: end dashboard -->`,
- the next dashboard comment, or
- the next heading of the same or a higher level than the heading it sits under. A deeper heading stays inside, as part of a text tile.

The grid measures its own width: under 720 pixels it uses at most two columns, and under 480 pixels (a phone) one. This applies in the editor's split preview too.

## Widgets

Every query table inside a grid is a widget. The comment on the line directly above the two-line query table says what kind:

| Comment | Shows | In the built-in wiki |
|---|---|---|
| `<!-- powerwiki: tile title="Open bugs" warn=5 alert=10 -->` | The number of work items the query returns, as one figure; edged amber at `warn`, red at `alert`. Tapping it opens the query in Boards | The query table |
| `<!-- powerwiki: chart type=pie groupBy=System.State -->` | A pie or bar chart; see [Work items and queries](Work-items-and-queries#query-charts) | The query table |
| `<!-- powerwiki: tree layout=list -->` | A tree query as a work item tree | A tree grid |
| `<!-- powerwiki: table -->`, or no comment | The query table | The query table |

Any widget's comment can take `span=2` (up to `span=4`, never more than the grid's columns) to cover more than one column. A tile counts up to 20,000 work item ids (shown as "20,000+" beyond that) and reads no work items.

### Text tiles

The Markdown between two widgets (paragraphs, lists, headings, images) becomes one text tile.

### Pull requests

```markdown
<!-- powerwiki: pullrequests repo="Name" status=active top=10 -->
[Pull requests in Name](https://dev.azure.com/<organization>/<project>/_git/Name/pullrequests)
```

Lists that repository's newest pull requests: title, number, author, age and its draft, review or closed state. `status` is `active` (the default), `completed`, `abandoned` or `all`; `top` is 1 to 50 (10 by default). It reads through the Git REST API under the `vso.code` scope the extension already has, and never votes, comments or changes anything. The link on the next line is what the built-in wiki shows, and what PowerWiki shows while the list loads or if it cannot.

Tiles and pull request lists work outside a grid too.

### Dashboard link cards

A link alone on its line to an Azure DevOps dashboard shows as a card with **Open dashboard**:

```markdown
https://dev.azure.com/<organization>/<project>/_dashboards/dashboard/<id>
```

The `*.visualstudio.com` form works too. It makes no API call. Write it absolute: the built-in wiki takes a link starting with `/` for a wiki page.

## Elsewhere

- **The built-in wiki** hides the comments, so a dashboard reads as its query tables, its text, the pull requests link and the dashboard link, one under another. See [Markdown differences](Markdown-differences).
- **Word and PDF exports** print the tiles in order, one per block.
- **VS Code** keeps the grid and the text tiles; the Boards and Repos widgets say they are unavailable, as query tables always have.
- **Mistakes** (an unknown option, an invalid value) show an inline message in the widget, or above the grid for the dashboard comment.

## Not offered

Pipeline and build status, test results, burndown and velocity: they would need the `vso.build`, `vso.test` or `vso.dashboards` scopes, and PowerWiki does not ask for them. See [Permissions and privacy](Permissions-and-privacy).
