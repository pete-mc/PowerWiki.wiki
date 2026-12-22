# Troubleshooting

## Search returns nothing, for everything

If an organization's search index is still building, the Azure DevOps Search service answers a valid query with zero results **and a reason code**. PowerWiki shows that reason instead of reporting that nothing matched, so read the message on the results panel — it usually says the index is still being prepared. Wait and retry.

## A renamed page looks like it has no history

It should not, in PowerWiki — reconstructing history across renames is a specific feature. See [History and versions](History-and-versions). If you are looking at the **built-in** wiki, that limitation is the platform's.

## My diagram edit did not change the picture on another page

Editing a shared diagram writes a new revision and repoints every referencing page. The toolbar tells you how many pages changed. If a page was not updated, it is usually because it references a *different* revision of the diagram rather than the one you edited.

Note that editing a shared diagram commits to the other referencing pages, so the change appears in their page history too.

## Superseded diagram files are piling up in .attachments

Expected, and not something PowerWiki can fix: the attachments API has no delete endpoint. See [Attachments](Attachments) for how to prune them with Git.

## A link to a page with a hyphen in its title does not work

Fixed in **1.4.1**. Azure DevOps stores a space in a page title as a hyphen, so a real hyphen is escaped as `%2D` — *List - Firewall rules* is stored as `List-%2D-Firewall-rules`. PowerWiki used to decode that escape too early, after which a real hyphen was indistinguishable from a space, and the link resolved to a page that did not exist.

Upgrade to 1.4.1 or later. See [Pages and navigation](Pages-and-navigation#how-page-titles-become-file-names).

## A mention shows as "unknown user"

The identity could not be resolved — usually a deleted user, or a host that does not expose the identity service. PowerWiki shows a neutral chip with the GUID on hover rather than the raw tag, and never rewrites your stored Markdown.

## `#1234` rendered as a work item badge, but I wanted a heading

That is intentional. A hash run followed immediately by a digit stays a work item reference. Write `# 1234 …` with a space. See [Markdown differences](Markdown-differences).

## A page renders differently in the built-in wiki

Expected for a small, documented set of features — callouts, newer Mermaid types, spaceless headings, embeds, and PowerWiki's charts, trees and dashboards. All of them degrade to readable text, or to a query table. See [Markdown differences](Markdown-differences).

## PDF export is missing in VS Code

It is hidden there on purpose: PDF export prints the rendered document, and a VS Code webview has no print pipeline. Word export is offered instead.

## The built-in wiki says "Error occurred in fetching query results"

The page probably has a query table written on one line, `::: query-table <id> :::`, as earlier PowerWiki versions wrote it. The built-in wiki cannot read that form and also leaves out the rest of the page. Open the page in PowerWiki 2.0 and save it: query tables are saved in the two-line form (`:::query-table <id>`, then `:::`). See [Markdown differences](Markdown-differences#query-tables).

## My chart or work item tree shows as plain text in the built-in wiki

`::: query-chart` and `::: workitem-tree` are PowerWiki only. To give built-in wiki readers the data, write a query table with a `<!-- powerwiki: chart … -->` or `<!-- powerwiki: tree … -->` comment on the line **directly** above it. See [Work items and queries](Work-items-and-queries#falling-back-in-the-built-in-wiki).

## My `<!-- powerwiki: … -->` comment does nothing

It must be alone on the line directly above the `:::query-table` line, with no blank line in between. A comment with an unknown kind or an invalid option shows a message above the table instead.

## "This query isn't a tree query"

A `tree` comment needs a saved **tree** query: in Boards, Queries, New query, choose *Tree of work items*, save it, and use its id. PowerWiki cannot create queries for you.

## A dashboard widget says it is unavailable

In VS Code and the local sandbox there is no Azure Boards or Repos connection, so widgets keep their place but show no data. In Azure DevOps, check that you can open the query or repository yourself: widgets run as you.

## There is no Resolve button on a comment

Azure DevOps lets only a comment's creator resolve or reopen it, so **Resolve** appears only on threads you started. Applying or dismissing someone else's suggestion answers the thread, and PowerWiki shows it as settled.

## A suggestion cannot be applied automatically

The lines the suggestion changes have since been rewritten. Read the diff (**View full diff**) and make the change by hand, or dismiss it.

## My save turned into a merge review

Someone else saved the page while you were editing. PowerWiki merged the two edits instead of overwriting theirs; review the result and save. See [Editing pages](Editing-pages#when-someone-else-saved-first).

## On a phone, Share copied the link instead of opening the share sheet

Azure DevOps runs PowerWiki in a frame that does not allow the browser's share sheet, so **Share** copies the link and says so. Paste it wherever you meant to share it; the link survives sign-in.

## On a phone, where are the menu and search icons?

In 2.0 they moved to the bottom bar: **Pages** and **Search**. The bar hides while you scroll down; scroll up a little to bring it back.

## Something else

Bugs and feature requests belong in [GitHub Issues](https://github.com/pete-mc/PowerWiki/issues).
