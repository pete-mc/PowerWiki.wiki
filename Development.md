# Development

PowerWiki is MIT-licensed and developed in the open at **[github.com/pete-mc/PowerWiki](https://github.com/pete-mc/PowerWiki)**. You need only Node.js 24.15+ and `npm install` — no Marketplace publisher access.

```bash
npm ci
npm test            # typecheck (tsc --noEmit) then unit tests
npm run build       # bundle into dist/
```

> `npm run build` **will not fail on a type error** — the bundler transpiles without checking. Always gate on `npm test`.

## Testing layers

| Command | What it exercises |
|---|---|
| `npm test` | Types and unit tests |
| `npm run test:e2e` | The real app in a real browser, against an in-memory wiki |
| `npm run test:vscode` | The extension in a real VS Code window |

There is also a **local sandbox** that runs the whole UI with no Azure DevOps at all:

```bash
npm run dev:sandbox     # http://localhost:3000/dist/sandbox.html
```

Append `?theme=dark` to check the dark theme, `?latency=800` to make loading states obvious, or `?searchInfoCode=2` to simulate an organization whose search index is still building. This is the right loop for rendering, editors, the page tree, export and theming — most of the codebase.

## Architecture in one paragraph

The same React application serves both extensions. Everything host-specific sits behind one interface, `WikiHost`, implemented three times — Azure DevOps, VS Code, and the sandbox. Nothing under the UI, rendering or export layers may import a host SDK, which is what makes a second host affordable: a feature is written once and appears wherever it can work. Hosts declare **capabilities** rather than features being flagged off, so an unavailable feature is absent rather than present and broken.

## Repository layout

| | |
|---|---|
| `src/app/` | The wiki shell, page tree, editors, comments panel |
| `src/rendering/` | Markdown, Mermaid and sanitisation boundaries |
| `src/export/` | Word and PDF export, including templates |
| `src/drawio/` | draw.io embed protocol, editor dialog, diagram rules |
| `src/wiki/` | Wiki page, comment and repository abstractions |
| `src/host/` | The `WikiHost` interface and the Azure DevOps implementation |
| `src/vscode/` | The VS Code extension and its webview host |
| `src/workItems/` | Azure Boards access for badges and query tables |
| `vss-extension.json` | Azure DevOps extension manifest and contributions |
| `overview.md` | The Marketplace listing |

`AGENTS.md` in the repository is the authoritative engineering guide — module boundaries, theming rules, the release process and the Azure DevOps API constraints that have already cost real time. `CONTRIBUTING.md` covers build, test and pull-request mechanics.

## Contributing

Contributions should preserve the core principle: **Azure DevOps remains the system of record**, while PowerWiki provides a more capable editing and rendering experience. Before implementing a feature, compare it with current Azure DevOps Wiki behaviour and document any intentional difference.
