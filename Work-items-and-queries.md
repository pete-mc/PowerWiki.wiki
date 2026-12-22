# Work items and queries

PowerWiki adds read-only Azure Boards rendering on top of ordinary wiki Markdown: badges, query tables, query charts and work item trees, and [dashboards](Dashboards) built from them. Nothing here needs a proprietary page format, and every chart and tree can be written so the built-in wiki still shows the data ([below](#falling-back-in-the-built-in-wiki)).

All of it needs only the read access to work items (`vso.work`) PowerWiki has always had. In VS Code and the local sandbox, which have no Azure Boards connection, query tables, charts and trees show an "unavailable" message.

## Work item badges

Write a work item reference and it renders as a rich badge showing the type, title and state:

```markdown
Fixed in #1234.
```

Clicking a badge opens the native Azure DevOps work item form.

> `#1234` is deliberately *not* treated as a heading, even though PowerWiki otherwise accepts headings without a space after the hashes. See [Markdown differences](Markdown-differences).

## Embedded query tables

Embed a saved query by ID and its results render inside the page:

```markdown
:::query-table 9a0fb95d-55b7-4fd3-af6b-30b8921ada61
:::
```

**The closing `:::` must be on its own line.** That is the form the built-in wiki reads and writes. The built-in wiki cannot read the one-line `::: query-table <id> :::` that earlier PowerWiki versions wrote: it shows "Error occurred in fetching query results" and leaves out the rest of the page. PowerWiki 2.0 still renders both forms, writes the two-line form, and converts the one-line form when you save a page. It never changes a page just because you opened it.

- The query runs in the current project and renders up to **200** matching work items.
- The table includes a link to open the query in the native Azure DevOps query experience.
- It is PowerWiki UI, because Azure DevOps does not expose its built-in query grid as a reusable extension control.

Query tables come across in Word and PDF exports.

## Query charts

*New in 2.0.*

```markdown
::: query-chart 9a0fb95d-55b7-4fd3-af6b-30b8921ada61 type=pie groupBy=System.State :::
::: query-chart 9a0fb95d-55b7-4fd3-af6b-30b8921ada61 type=bar groupBy=System.AssignedTo title="Open bugs by owner" top=8 :::
```

A query chart runs the saved query, counts its work items by one field, and draws the counts as a Mermaid pie or bar chart. It follows the light or dark theme, opens in the zoom viewer, downloads as SVG, and exports to Word and PDF.

| Option | Default | Meaning |
|---|---|---|
| `type` | `pie` | `pie` or `bar` |
| `groupBy` | `System.State` | Any field's reference name, custom fields included. `System.AssignedTo` counts by display name; `System.Tags` counts each tag once per item. The field need not be a column of the query |
| `title` | none | Quote it when it contains spaces |
| `top` | `12` | Most slices or bars, 2 to 50; the rest are summed into "Other" |

A chart counts up to 1,000 work items and says so when there are more. **The built-in wiki shows this line as plain text**; for a chart that falls back to a table there, see [below](#falling-back-in-the-built-in-wiki).

## Work item trees

*New in 2.0.*

```markdown
::: workitem-tree 1234 :::
::: workitem-tree 1234 depth=3 types="Feature,User Story" hideDone :::
::: workitem-tree 1234 layout=list :::
```

Draws a work item and its descendants over parent–child links. Each box shows the type, id and title, coloured by state; click one to open the work item.

| Option | Default | Meaning |
|---|---|---|
| `depth` | `2` | Levels of children, 1 to 5 |
| `types` | all | Comma-separated type names to show; quote the list when a name has a space |
| `hideDone` | off | Leaves out Completed and Removed work items |
| `direction` | `auto` | `down` puts children under their parent; `right` beside it. `auto` turns the tree on its side when it would be too wide to read top-down |
| `layout` | `diagram` | `list` shows an indented, collapsible outline with state chips |

On a phone a tree without a `layout` shows as the list, with **Show diagram** to switch. At most 25 children are drawn under one work item and 150 in one tree; the note under the tree says when it is larger. Work items you cannot see are left out, and the note says how many. **The built-in wiki shows this line as plain text.**

## Falling back in the built-in wiki

*New in 2.0.* `::: query-chart` and `::: workitem-tree` are PowerWiki only. To keep the data on the page for readers of the built-in wiki, write an ordinary query table with a PowerWiki comment on the line directly above it:

```markdown
<!-- powerwiki: chart type=pie groupBy=System.State -->
:::query-table 9a0fb95d-55b7-4fd3-af6b-30b8921ada61
:::

<!-- powerwiki: tree layout=list hideDone -->
:::query-table be2a3b00-0fde-4d56-a66e-cc39ecd9d68f
:::
```

The built-in wiki hides the comment and renders the query table. PowerWiki reads the comment and draws a chart or tree instead, with **Show table** in its header to switch.

- `chart` takes the query chart options (`type`, `groupBy`, `title`, `top`).
- `tree` takes `types`, `hideDone`, `direction` and `layout`. The query must be a **tree query**: in Boards, Queries, New query, choose *Tree of work items* and save it. The query decides the depth, filters and order, and the built-in wiki shows it as an expandable tree grid. A flat query with a `tree` comment shows a message and the table.
- **The comment must be alone on the line directly above the `:::query-table` line.** With a blank line between them it does nothing, in either wiki. Never put options inside the `:::query-table` line itself: the built-in wiki then cannot read the query id.

PowerWiki only reads work items, so it cannot create queries: make the query in Boards and paste its id. The slash command list offers both kinds: entries such as **Query chart (shows a table in the built-in wiki)** write the comment form, and those labelled **PowerWiki only** write the directives.

The same comments build [dashboards](Dashboards): query tiles, charts, trees and pull request lists in a grid.

## Identity mentions

Azure DevOps stores a mention as `@<identity-guid>` and resolves the name at render time. PowerWiki does the same, so mentions read as `@Ada Lovelace` rather than a raw GUID, and group mentions drop the `[project]\` scope prefix the platform adds.

The lookup goes through the host's **identity service contribution** — the service behind the Azure DevOps people picker — rather than the Identities or Graph REST APIs. The host performs it in the parent frame under your own session, so **PowerWiki requests neither `vso.identity` nor `vso.graph`**. That matters operationally: adding a scope parks every installed copy of the extension at "Pending review" until an administrator re-approves it.

An identity that cannot be resolved — a deleted user, or a host without the service — renders as a neutral `@unknown user` chip with the GUID on hover, never as the raw tag. The stored Markdown is never rewritten.

## The other direction

Wiki pages can also be read *from* a work item, in a Power Wiki tab on the form. See [Power Wiki on work items](Power-Wiki-on-work-items).
