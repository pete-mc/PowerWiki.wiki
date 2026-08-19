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

Expected for a small, documented set of features — callouts, KaTeX, newer Mermaid types and spaceless headings. All of them degrade to readable text. See [Markdown differences](Markdown-differences).

## PDF export is missing in VS Code

It is hidden there on purpose: PDF export prints the rendered document, and a VS Code webview has no print pipeline. Word export is offered instead.

## Something else

Bugs and feature requests belong in [GitHub Issues](https://github.com/pete-mc/PowerWiki/issues).
