# PowerWiki in VS Code

**[ADO PowerWiki for VS Code](https://marketplace.visualstudio.com/items?itemName=dataversepowertools.powerwiki-vscode)** gives you PowerWiki's rendering and editing against a **cloned wiki repository** — no Azure DevOps connection, no sign-in, no personal access token. Everything comes from the files on disk and `git`.

The Explorer is the page tree. Click a Markdown file belonging to a wiki and it opens as a rendered page instead of raw text.

```bash
code --install-extension dataversepowertools.powerwiki-vscode
```

Requires VS Code 1.101 or later (2.0). The extension also offers the PowerWiki MCP server to VS Code's agent mode; turn that off with the `powerwiki.mcpServer.enabled` setting. See [AI assistants and MCP](AI-assistants-and-MCP).

## What works

| | |
|---|---|
| Browse and render | Markdown (CommonMark + GFM), Mermaid, KaTeX, callouts, `[[_TOSP_]]` |
| Navigate | Wiki links open the target page's file, so the Explorer stays in step |
| Search | Full-text across the wiki, with highlighted snippets |
| Edit | Code, split and rich-text editors; drafts autosave; a save over a file that changed on disk is merged and shown for review |
| Paste | Word, Google Docs, Confluence and web content pastes as clean Markdown; embedded images become attachments |
| Task lists | Tick and untick `- [ ]` items in the page view; each tick saves the file |
| Page operations | Create, rename, move, reorder (`.order` is maintained), delete |
| Attachments | Insert, list and **replace** — a local file has none of the API's create-only limits |
| Diagrams | draw.io round-trips, storing revisions in `.attachments` |
| History | `git log --follow`, so a renamed page keeps its whole history |
| Export | Word (.docx), through a save dialog — optionally with your own template |
| Narrow panels | Under 760 px wide, the [phone layout](Using-PowerWiki-on-a-phone): a bottom bar, a Pages sheet with Favourites and Recent (kept in the workspace's state), larger type, tables as cards, and section editing |
| Dashboards | The grid, text tiles and dashboard link cards render; Boards and Repos widgets say they are unavailable |

## What is missing, and why

These need the Azure DevOps service rather than the files, so they are **absent rather than broken**:

- **Comments** — stored by the service, not in the repository. That includes [comments on selected text, suggested edits, reactions and Needs your review](Comments-and-suggestions).
- **Follow and notifications** — a subscription held by the service.
- **Work item badges and `@mentions`** — rendered exactly as written, with nothing fetched to fill them in. `#1234` stays `#1234`.
- **Query tables, query charts, work item trees, dashboard tiles and pull request lists** — they show an "unavailable" message, and the Markdown is left as written.
- **Embedded YouTube, Loom, Figma and Power BI frames** — the links stay links, because a webview cannot send the Referer YouTube requires and Power BI's sign-in does not work in desktop applications.
- **PDF export** — it works by printing, and a VS Code webview has no print pipeline. Word export is offered instead.

## Finding your wiki

Three layouts work with no configuration:

1. the wiki clone **is** the folder you opened;
2. the wiki is **one folder of a multi-root workspace**;
3. the wiki is a **subfolder** — a docs wiki inside a code repository.

A folder is treated as a wiki when it has a `.order` file, or Markdown plus an `.attachments` folder. If yours is nested deeper or looks like neither, name it explicitly:

```jsonc
{
  "powerwiki.wikiRoots": ["docs/Product.wiki"],   // absolute, or relative to the first folder
  "powerwiki.discoveryDepth": 4,                  // how deep to search (default 2)
  "powerwiki.includeMarkdownFolders": false,      // treat any Markdown folder as a wiki
  "powerwiki.openWikiPagesInPowerWiki": true      // hand wiki pages to PowerWiki
}
```

Only Markdown *inside a detected wiki* is handed to PowerWiki; every other `.md` file opens as text as usual.

## Which tab a page opens in

Pages follow VS Code's own convention. A single Explorer click opens the page in the reusable **preview** tab, so browsing a wiki leaves one tab rather than a trail. Double-clicking, or starting to edit, makes the tab permanent, and a page already open is revealed rather than opened twice.

## Saving

Saving writes the file. It does **not** commit — that stays with your normal Git workflow, unlike the Azure DevOps wiki where every save is a commit. When the page is also open in a text editor, PowerWiki edits that document and saves it, so the change lands in your undo stack rather than behind the editor's back.

If the file changed on disk after you started editing (a `git pull`, another editor), PowerWiki merges your edit with the new file and shows the result for review, marking overlapping lines for you to resolve — the same flow as in Azure DevOps. Saving also writes query tables in the two-line form the built-in wiki reads.

## Commands

| Command | What it does |
|---|---|
| PowerWiki: Open in PowerWiki | Render the selected Markdown file as a page |
| PowerWiki: Open as Markdown | Show the current page's raw source |
| PowerWiki: Open Wiki Home | Open the home page of a wiki in the workspace |
| PowerWiki: Rescan Workspace for Wikis | Re-run discovery after moving folders |

## One codebase

Both extensions render the same React application. Everything host-specific sits behind a single `WikiHost` interface, so a feature is written once and appears in both wherever it can work.
