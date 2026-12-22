# Installation

## Azure DevOps

Install **[PowerWiki](https://marketplace.visualstudio.com/items?itemName=dataversepowertools.powerwiki)** from the Marketplace into your organization. An organization administrator has to approve the requested scopes the first time.

Afterwards, **Power Wiki** appears:

- as a project-level hub group in the left navigation, and
- under the project **Overview** menu, and
- as a **Power Wiki** tab on every work item form (see [Power Wiki on work items](Power-Wiki-on-work-items)).

The built-in **Wiki** hub is untouched and stays where it was. Both read the same wikis, so you can move between them freely.

### Requirements

- An Azure DevOps project with at least one wiki. PowerWiki does not create wikis — provision one in the built-in experience first.
- Azure DevOps Services. Azure DevOps Server works where the same extension APIs are available.

### Scopes requested

| Scope | Used for |
|---|---|
| `vso.wiki_write` | Read and write pages, page moves, attachments and comments |
| `vso.work` | **Read** work items and saved queries, for badges, query tables, charts, trees and dashboard tiles |
| `vso.code` | Read the wiki's backing Git repository, for page history and the byline, and a repository's pull requests for dashboards |
| `vso.notification_write` | Follow/unfollow page subscriptions |

**Upgrading to 2.0 needs no re-approval:** it asks for exactly the same scopes as 1.x. `vso.work` is read-only, and stays that way — see [Permissions and privacy](Permissions-and-privacy) for why the work item tab needs nothing more.

## VS Code

```bash
code --install-extension dataversepowertools.powerwiki-vscode
```

It works entirely off a **cloned wiki repository** — no sign-in and no personal access token. See [PowerWiki in VS Code](PowerWiki-in-VS-Code).

## AI assistants

```bash
npx -y powerwiki-mcp --help
```

The MCP server runs on your own machine. See [AI assistants and MCP](AI-assistants-and-MCP), or **⋮ › Use with AI assistants…** in PowerWiki for steps with your organisation filled in.

## Versions

Both extensions and the `powerwiki-mcp` package carry the same version number, so a given version means the same PowerWiki in all three places.
