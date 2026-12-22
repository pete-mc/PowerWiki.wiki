# Permissions and privacy

## Your content stays yours

PowerWiki stores **nothing outside Azure DevOps**. Every page stays plain, portable Markdown in your wiki's Git repository that renders in the built-in wiki, in clones, and in any Markdown tool. Attachments and diagrams are ordinary files in `.attachments`. Comments, anchored comments, suggested edits and reactions are ordinary Azure DevOps wiki comments. Your **Favourites** and **Recent** pages are kept per user in Azure DevOps' extension data service, and are not written to the wiki.

There is no PowerWiki service, no external storage and no telemetry endpoint of its own. Uninstalling it leaves the wiki exactly as it was.

## Scopes, and why each one

| Scope | Used for |
|---|---|
| `vso.wiki_write` | Read and write pages, moves, attachments and comments |
| `vso.work` | **Read** work items and saved queries, for badges, query tables, query charts, work item trees and dashboard tiles |
| `vso.code` | Read the wiki's backing Git repository, for page history and the byline; read a repository's pull requests for a dashboard's pull requests list |
| `vso.notification_write` | Follow/unfollow page subscriptions |

**2.0 adds no scope.** Everything new in 2.0 works within these four, so upgrading needs no re-approval.

## Scopes deliberately *not* requested

Adding a scope parks every installed copy of the extension at "Pending review" until an administrator re-approves it, so PowerWiki treats scope growth as a real cost and works within what it already has.

- **`vso.identity` / `vso.graph`** — `@mention` names are resolved through the host's identity service, in the parent frame under your own session, rather than through the Identities or Graph APIs.
- **`vso.work_write`** — the [work item tab](Power-Wiki-on-work-items) reads *and adds* wiki links using the work item form's own service, which acts as the signed-in user on the open form rather than through the extension's API token. Linking a page therefore needs no write scope at all.
- **`vso.code_write`** — this is why attachments cannot be overwritten or deleted, and why superseded [draw.io](Diagrams-with-draw-io) revisions accumulate. Prune them by cloning the wiki repository and using Git.
- **`vso.dashboards`, `vso.build`, `vso.test`** — which is why [dashboards](Dashboards) are built from saved queries and repositories, and why pipeline, test and burndown widgets are not offered.

## Outbound network

PowerWiki itself contacts only Azure DevOps, plus:

- **`embed.diagrams.net`**, only while the draw.io editor dialog is open. Diagram content is exchanged in-page and is **not uploaded**. Viewing a page containing diagrams never contacts diagrams.net, because a stored diagram is just a PNG.
- **An embedded service**, only when a page has a [YouTube, Loom, Figma or Power BI link](Reading-and-rendering#embeds) on a line of its own. YouTube is embedded from `youtube-nocookie.com`. PowerWiki passes no tokens to any of them.

The [MCP server](AI-assistants-and-MCP) runs on your own machine and talks only to the organisations you add.

## Rendering safety

Rendered HTML is sanitised before insertion, and anything read back out of the rendered page is re-validated before it reaches a URL. Search snippets and page names are rendered as text nodes rather than markup. Wiki content is written by contributors, and is treated as untrusted input throughout.
