# PowerWiki

**The wiki you already have, the experience it deserves.**

PowerWiki adds a **Power Wiki** hub beside the built-in Azure DevOps Wiki and reads and writes the *same* wiki Git repositories. There is no migration, no proprietary page format and no lock-in: turn it off tomorrow and your wiki is untouched.

It ships as two extensions sharing one codebase:

| | |
|---|---|
| **[PowerWiki for Azure DevOps](https://marketplace.visualstudio.com/items?itemName=dataversepowertools.powerwiki)** | A hub inside your project, next to the built-in wiki |
| **[ADO PowerWiki for VS Code](https://marketplace.visualstudio.com/items?itemName=dataversepowertools.powerwiki-vscode)** | The same experience against a cloned wiki, with no sign-in |

## Why teams use it

- **Today's Mermaid, today's Markdown.** Mermaid v11, GitHub-style callouts, KaTeX maths and syntax-highlighted code, instead of the renderer versions frozen inside Azure DevOps.
- **draw.io diagrams in the wiki**, stored as ordinary PNGs that stay editable.
- **Export to Word and PDF**, optionally through your own corporate template.
- **Azure Boards on the page** — work item badges and live query tables.
- **Documentation inside the work item** — a Power Wiki tab on every work item form.
- **An editor worth using** — Monaco, slash commands, autosaved drafts and a rich-text mode.

## Start here

- **[Installation](Installation)** — install either extension, and what permissions are asked for
- **[Reading and rendering](Reading-and-rendering)** — everything PowerWiki renders
- **[Editing pages](Editing-pages)** — the three editors and their tools

## Principles

PowerWiki is deliberately **additive**. The built-in wiki stays available to everyone, Azure DevOps remains the system of record, and pages stay plain Markdown in your own Git repository. PowerWiki-specific niceties degrade to readable text everywhere else — see [Markdown differences](Markdown-differences) for the handful of intentional deviations.

Source, issues and licence: [github.com/pete-mc/PowerWiki](https://github.com/pete-mc/PowerWiki) (MIT).
