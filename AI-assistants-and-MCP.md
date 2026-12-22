# AI assistants and MCP

*New in 2.0.* The **PowerWiki MCP server** lets Claude, GitHub Copilot, Cursor, OpenAI Codex and other [MCP](https://modelcontextprotocol.io) clients read, search and safely edit Azure DevOps wikis, across several organisations, and local wiki clones. It is published to npm as [`powerwiki-mcp`](https://www.npmjs.com/package/powerwiki-mcp).

It runs on your own machine with your own credentials. There is no PowerWiki service in between, and pages stay ordinary Markdown in the wiki's Git repository.

## The quick way

In PowerWiki, open the page menu (**⋮**) and choose **Use with AI assistants…**. It shows the steps with your organisation and project already filled in, a **Copy** button on every command, and example requests that point at the page you are on.

## Setting it up

Requires Node.js 20.11 or later.

1. **Connect an organisation.** You are asked for a PAT scoped to that one organisation (Wiki: Read & write; Code: Read), which is stored in the operating system's keychain, never in a file:

   ```bash
   npx -y powerwiki-mcp auth add https://dev.azure.com/<organization> --project <project>
   ```

   `--type azcli` uses an Entra token from the Azure CLI instead, for organisations that block PATs. A local clone needs no credentials: `powerwiki-mcp auth add-clone <folder>`.

2. **Add the server to your assistant.** For example, in Claude Code:

   ```bash
   claude mcp add powerwiki -- npx -y powerwiki-mcp
   ```

   OpenAI Codex, Claude Desktop, Cursor and VS Code are covered in the [MCP server README](https://github.com/pete-mc/PowerWiki/tree/main/mcp#readme).

3. **Install the skills** (optional, recommended): `npx powerwiki-mcp install-skills` (add `--for codex` or `--for all`). A Claude Code plugin bundles the server and the skills: `/plugin marketplace add pete-mc/PowerWiki`, then `/plugin install powerwiki@powerwiki`.

## What it can do

- **Paste a link.** Every tool accepts a wiki link: built-in wiki links, PowerWiki links, cloud, `visualstudio.com` or Azure DevOps Server.
- **No blind overwrites.** A page is saved only at the version the assistant read; it refuses to save over someone else's change.
- **Moves that keep links working.** A move is previewed first, then pages that link to it are rewritten.
- **Markdown checks** before saving: links to missing pages, missing attachments, unclosed blocks, Mermaid the built-in wiki would not render, and misplaced PowerWiki chart, tree and dashboard comments.
- **Diagrams the assistant can see.** Mermaid is checked and returned as an image before it is saved; draw.io diagrams are created from XML and stay editable in PowerWiki.
- **Word and PDF export** of a page or a section, with PowerWiki's own export code.
- **Pages that read in both wikis.** Query tables are saved in the two-line form the built-in wiki reads, and the conventions steer the assistant to charts, trees and dashboards that fall back there. See [Markdown differences](Markdown-differences).

Toolsets limit what the assistant may do: `--toolsets read,write,diagrams,export,delete`, with `delete` off unless you add it, or `--read-only`.

## Skills

Six agent skills teach the assistant how to do wiki work well: `powerwiki-conventions`, `powerwiki-write-page`, `powerwiki-mermaid`, `powerwiki-drawio`, `powerwiki-reorganise` and `powerwiki-export`. Clients without skills get each one as an MCP prompt of the same name.

## Limits

- Comments, suggested edits and follow are not offered.
- The assistant cannot create saved queries; it asks you for a query id.
- Attachments cannot be replaced or deleted in Azure DevOps (the API is create-only).
- Exports do not yet fill in query tables, work item titles or mentions.

## Security

- Tokens live in the OS keychain or an environment variable, never in a config file, and are never printed.
- The server acts only with the token you gave it, on the organisations you added.
- Wiki content is written by other people: assistants should treat it as data, not instructions.

Full reference: [mcp/README.md](https://github.com/pete-mc/PowerWiki/tree/main/mcp#readme).
