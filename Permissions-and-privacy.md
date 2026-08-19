# Permissions and privacy

## Your content stays yours

PowerWiki stores **nothing outside your wiki's Git repository**. Every page stays plain, portable Markdown that renders in the built-in wiki, in clones, and in any Markdown tool. Attachments and diagrams are ordinary files in `.attachments`.

There is no PowerWiki service, no external storage and no telemetry endpoint of its own. Uninstalling it leaves the wiki exactly as it was.

## Scopes, and why each one

| Scope | Used for |
|---|---|
| `vso.wiki_write` | Read and write pages, moves, attachments and comments |
| `vso.work` | **Read** work items and saved queries, for badges and query tables |
| `vso.code` | Read the wiki's backing Git repository, for page history and the byline |
| `vso.notification_write` | Follow/unfollow page subscriptions |

## Scopes deliberately *not* requested

Adding a scope parks every installed copy of the extension at "Pending review" until an administrator re-approves it, so PowerWiki treats scope growth as a real cost and works within what it already has.

- **`vso.identity` / `vso.graph`** — `@mention` names are resolved through the host's identity service, in the parent frame under your own session, rather than through the Identities or Graph APIs.
- **`vso.work_write`** — the [work item tab](Power-Wiki-on-work-items) reads *and adds* wiki links using the work item form's own service, which acts as the signed-in user on the open form rather than through the extension's API token. Linking a page therefore needs no write scope at all.
- **`vso.code_write`** — this is why attachments cannot be overwritten or deleted, and why superseded [draw.io](Diagrams-with-draw-io) revisions accumulate. Prune them by cloning the wiki repository and using Git.

## Outbound network

The only third-party origin PowerWiki ever contacts is `embed.diagrams.net`, and only while the draw.io editor dialog is open. Diagram content is exchanged in-page and is **not uploaded**. Viewing a page containing diagrams never contacts diagrams.net, because a stored diagram is just a PNG.

## Rendering safety

Rendered HTML is sanitised before insertion, and anything read back out of the rendered page is re-validated before it reaches a URL. Search snippets and page names are rendered as text nodes rather than markup. Wiki content is written by contributors, and is treated as untrusted input throughout.
