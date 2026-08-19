# Pages and navigation

## The page tree

The left rail is the wiki's page hierarchy. It loads a level at a time so a large wiki stays responsive, then upgrades to the full page list in the background — after which expanding a node is instant and the name filter can match a page nobody has opened.

- **Resizable** — drag the rail's right edge; double-click the handle to reset.
- **Filter by name** — type in the rail to narrow the tree, with matches highlighted.
- **Drag and drop** to reorder pages and move them between parents.

## Page operations

From the tree's context menu or the page menu:

| | |
|---|---|
| **New page / Add subpage** | Creates the page and opens it ready to edit |
| **Rename** | Renames the page, updating inbound links (below) |
| **Move** | Re-parents a page, with a destination picker |
| **Delete** | Removes the page |
| **Reorder** | Drag within the tree; the wiki's page order is maintained |

## Renames update inbound links

When you rename or move a page, PowerWiki finds every page that links to it, shows you which ones are affected, and rewrites them on confirm. Without this, renaming quietly breaks every link into the page — the built-in wiki leaves you to find them yourself.

The same machinery repoints diagram references when a shared draw.io diagram is edited.

## Search

Two different things, deliberately:

- **Tree filter** — matches page *names* locally as you type, instantly.
- **Full-text search** — searches page *content* through the Azure DevOps Search service, the same index the built-in wiki uses, with highlighted snippets. Results can come from any wiki in the project.

Content search needs no extra scope. If an organization's search index is still building, the service answers a valid query with zero results and a reason code — PowerWiki shows that reason rather than claiming nothing matched.

## How page titles become file names

Worth knowing, because it explains file names that look odd in the repository.

Azure DevOps stores a wiki page as a file named after its title, with **spaces replaced by hyphens**. A hyphen that is genuinely part of the title is therefore escaped as `%2D`, so the page *List - Firewall rules* is stored as:

```
List-%2D-Firewall-rules.md
```

You never have to type that — link to pages by their title, or use the page-link picker. PowerWiki resolves both the literal reading and the file-name reading, so links to titles containing hyphens, spaces or both work.

> Links to such pages were broken before **1.4.1** ([GitHub #29](https://github.com/pete-mc/PowerWiki/issues/29)): the escape was decoded too early, making a real hyphen indistinguishable from one that had been a space.

## Deep links

Page URLs use the hash, so browser back and forward work, links are shareable, and a link to a heading anchor lands on that heading. Heading permalinks copy a full Azure DevOps URL rather than a bare fragment.
