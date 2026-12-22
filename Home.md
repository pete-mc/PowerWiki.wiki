# PowerWiki

**The wiki you already have, the experience it deserves.**

PowerWiki adds a **Power Wiki** hub beside the built-in Azure DevOps Wiki and reads and writes the *same* wiki Git repositories. There is no migration, no proprietary page format and no lock-in: turn it off tomorrow and your wiki is untouched.

It ships as two extensions sharing one codebase, plus a server for AI assistants:

| | |
|---|---|
| **[PowerWiki for Azure DevOps](https://marketplace.visualstudio.com/items?itemName=dataversepowertools.powerwiki)** | A hub inside your project, next to the built-in wiki |
| **[ADO PowerWiki for VS Code](https://marketplace.visualstudio.com/items?itemName=dataversepowertools.powerwiki-vscode)** | The same experience against a cloned wiki, with no sign-in |
| **[powerwiki-mcp](https://www.npmjs.com/package/powerwiki-mcp)** | An MCP server so AI assistants can read, search and safely edit your wiki |

## What's new in 2.0

- **[Comments and suggestions](Comments-and-suggestions)** — comment on selected text, suggest an edit the page's editors apply through a merge review, react, and work through **Needs your review**.
- **Merge on conflict** — if someone else saved while you were editing, the two edits are merged and shown before saving. See [Editing pages](Editing-pages#saving).
- **Task lists you tick in the page**, and **paste from Word and web pages** as clean Markdown.
- **[Query charts and work item trees](Work-items-and-queries)**, which can fall back to a query table in the built-in wiki.
- **[Dashboards](Dashboards)** — tiles, charts, trees, tables and pull requests in a grid on a wiki page.
- **Embeds** — YouTube, Loom, Figma and Power BI links play in the page. See [Reading and rendering](Reading-and-rendering#embeds).
- **[Using PowerWiki on a phone](Using-PowerWiki-on-a-phone)** — a bottom bar, a search-first Pages sheet with Favourites and Recent, reading mode, and section editing with **Add photo**.
- **[AI assistants and MCP](AI-assistants-and-MCP)** — `npx powerwiki-mcp`, agent skills, and **⋮ › Use with AI assistants…**.
- **A faster first page** — requests run in parallel and the page tree from your last visit shows at once; on a throttled mid-range phone a page you come back to shows its text in about three seconds.
- **VS Code** — the extension offers the PowerWiki MCP server to agent mode, and now needs VS Code 1.101 or later. See [PowerWiki in VS Code](PowerWiki-in-VS-Code).

**Unchanged:** the permissions PowerWiki asks for, and how pages are stored. Query tables are now saved in the two-line form the built-in wiki reads; see [Markdown differences](Markdown-differences#query-tables).

## Why teams use it

- **Today's Mermaid, today's Markdown.** Mermaid 13, GitHub-style callouts, KaTeX maths and syntax-highlighted code, instead of the renderer versions frozen inside Azure DevOps.
- **draw.io diagrams in the wiki**, stored as ordinary PNGs that stay editable.
- **Export to Word and PDF**, optionally through your own corporate template.
- **Azure Boards on the page** — work item badges, live query tables, charts, work item trees and dashboards that still read in the built-in wiki.
- **Review on the page** — comments on the exact words, and suggested edits applied in one step.
- **Works on a phone** — a layout made for small screens, with section editing.
- **Documentation inside the work item** — a Power Wiki tab on every work item form.
- **An editor worth using** — Monaco, slash commands, autosaved drafts and a rich-text mode.

## Start here

- **[Installation](Installation)** — install either extension, and what permissions are asked for
- **[Reading and rendering](Reading-and-rendering)** — everything PowerWiki renders
- **[Editing pages](Editing-pages)** — the three editors and their tools
- **[Using PowerWiki on a phone](Using-PowerWiki-on-a-phone)** — reading and editing on the move

## Principles

PowerWiki is deliberately **additive**. The built-in wiki stays available to everyone, Azure DevOps remains the system of record, and pages stay plain Markdown in your own Git repository. PowerWiki-specific niceties degrade to readable text everywhere else — see [Markdown differences](Markdown-differences) for the handful of intentional deviations.

Source, issues and licence: [github.com/pete-mc/PowerWiki](https://github.com/pete-mc/PowerWiki) (MIT).
