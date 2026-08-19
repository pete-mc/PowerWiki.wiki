# Markdown differences

PowerWiki aims to render everything the built-in Azure DevOps Wiki renders, plus more. A few behaviours differ on purpose. In every case **the stored Markdown is untouched** — the difference is only in what PowerWiki draws.

## Things PowerWiki renders that the built-in wiki does not

| | |
|---|---|
| Newer Mermaid diagram types | architecture, block, kanban, sankey, XY chart and others from Mermaid v11 |
| GitHub-style callouts | `> [!NOTE]`, `[!TIP]`, `[!WARNING]` — plain block quotes elsewhere |
| KaTeX maths | inline `$…$` and display `$$…$$` |
| Headings without a space | see below |

These degrade gracefully: a reader in the built-in wiki sees readable text, not broken markup.

## Image size

The Azure DevOps [image-size syntax](https://learn.microsoft.com/en-us/azure/devops/project/wiki/markdown-guidance?view=azure-devops#image-size) is supported:

```markdown
![Image alt text](./image.png =500x250)
![Image alt text](./image.png =500x)
```

CommonMark expects a quoted title in that position, so a stock Markdown parser rejects the whole image and renders the author's Markdown as literal text. PowerWiki parses the suffix into width and height ahead of the built-in image rule, using the parser's own link helpers so bracket nesting and `<...>` destinations keep working.

Sizes survive the rich-text round trip and are honoured by the Word export. Images are capped at the column width, so an oversized value cannot break the layout.

## Headings without a space

CommonMark requires a space after the hashes, so `#Overview` is a literal paragraph in the built-in wiki. PowerWiki **also accepts the spaceless form** — `#Overview`, `###Release notes`, levels one to six — and renders it as the matching heading, with an anchor id and permalink.

**The one exception is a hash run followed immediately by a digit.** `#1234` stays an Azure Boards work item reference, because that shorthand is far more common in wiki text than a heading whose title starts with a number. Write `# 2024 roadmap` with the space when a heading really does begin with digits.

This is an intentional difference: a spaceless heading renders as a paragraph in the built-in wiki.

## What PowerWiki will not do

It will not add syntax that cannot degrade gracefully when the same page is viewed in the standard Azure DevOps Wiki. That constraint is why badges, query tables and callouts all look like ordinary Markdown when PowerWiki is not doing the rendering.
