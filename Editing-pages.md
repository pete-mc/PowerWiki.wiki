# Editing pages

Open **Edit page** from the page menu, or press the edit action on any page. On a phone, each heading has a pencil that edits just that section: see [Using PowerWiki on a phone](Using-PowerWiki-on-a-phone#editing-a-section). To propose a change instead of making it, choose **Suggest edit**: see [Comments and suggestions](Comments-and-suggestions#suggested-edits).

## Three editors

Switch with the mode selector in the editor toolbar:

| Mode | What it is |
|---|---|
| **Code** | Monaco (the VS Code editor) on the Markdown source |
| **Split Code** | Monaco on the left, live preview on the right |
| **Rich Text** | A WYSIWYG surface that round-trips to Markdown |

Monaco brings word wrap, multi-cursor, find and replace, and Azure DevOps theming.

## Slash commands

Type `/` anywhere for a searchable palette:

Heading 1–3 · Bold · Italic · Inline code · Code block · Quote · Bulleted list · Numbered list · **Table** · Link · **Work item reference** · **Diagram** · **Query table** · **Query chart** · **Work item tree** · **Insert dashboard** · **Query tile** · **Pull requests**

`/Diagram` opens the draw.io editor; `/Query table` inserts the embedded-query syntax. The chart, tree, tile and pull request entries labelled "shows a table in the built-in wiki" (or a tree grid, or a link) write the forms that fall back there; the ones labelled "PowerWiki only" write the shorter directives. See [Work items and queries](Work-items-and-queries) and [Dashboards](Dashboards).

### Mermaid starters

The palette also inserts ready-made Mermaid skeletons for every supported diagram type — flowchart, sequence, class, state, entity relationship, user journey, Gantt, pie, quadrant, mindmap, timeline, Git graph, architecture, block, kanban, sankey, XY chart and requirement — so you start from working syntax rather than a blank fence.

## Keyboard shortcuts

| | |
|---|---|
| `Ctrl+B` | Bold |
| `Ctrl+I` | Italic |
| `Ctrl+K` | Link |

## Pickers

- **Page-link picker** — search the wiki by name and insert a link to any page.
- **Attachment picker** — browse files already in `.attachments`, with image previews, and insert a reference.

## Pasting from Word and web pages

*New in 2.0.* Paste from Word, Outlook, Google Docs, Confluence or a web page and get clean Markdown: headings, bold and italic, links, nested lists (including Word's numbered paragraphs), tables, inline code and code blocks, with fonts, colours and Office markup stripped.

- A simple table becomes a GFM table; a table whose cells hold lists or code blocks stays an HTML table.
- Images embedded in the clipboard upload as attachments. Images Word and Outlook only reference as local files cannot be read by the browser, so they are left out with a notice rather than written as broken links.
- **Ctrl+Shift+V**, a plain-text clipboard, text copied from a code editor, or a cursor inside a code block still paste plain text.

## Task lists

`- [ ] To do` and `- [x] Done` render as checkboxes. *New in 2.0:* tick and untick them in the page view, without opening the editor. Each tick saves the page, changing only the character between the brackets, and appears in the page history like any edit. If the page changed since you opened it, nothing is overwritten: the latest version loads and a message says the tick was not saved. In the editor's preview the checkboxes are read-only.

## Images

**Paste or drop** an image into any editor. It uploads to `.attachments` and the Markdown reference is inserted at the cursor.

Azure DevOps' image-size suffix is supported and survives the rich-text round trip:

```markdown
![Diagram](./image.png =500x250)
```

## Tables

In **Rich Text** mode a floating toolbar appears at the table you are in, for inserting, deleting and reordering rows and columns without hand-editing pipes.

## Not losing work

- **Unsaved-changes guard** — refreshing or closing the tab mid-edit prompts first.
- **Draft autosave** — edits are kept locally as you type, and offered back for one-click recovery if you come back to a page you left mid-edit.

## Saving

Saving commits to the wiki's Git repository through the Azure DevOps Wiki API. Every save carries the version the edit started from, so a change someone else saved in the meantime is never silently overwritten.

### When someone else saved first

*New in 2.0.* If the page was saved in between (in PowerWiki, the built-in wiki, or through the API), PowerWiki merges the two edits line by line against the version you started from:

- **Different parts of the page:** the edits are combined and shown side by side. **Save merged** saves; **Back to editing** keeps the merged text in the editor. Nothing is saved without that review.
- **The same lines:** each overlapping block is written into the Markdown editor between markers, your text above theirs:

  ```text
  <<<<<<< Your changes
  your version
  =======
  their version
  >>>>>>> Saved by someone else
  ```

  Keep what you want, delete the marker lines, then save. Saving is blocked while any marker remains.
- **The same change on both sides:** there is nothing left to save, and the editor says so.

An autosaved draft keeps the version it started from, so restoring a draft and saving it still merges. The built-in wiki does not merge; this flow is PowerWiki's own.

### Query tables

Saving writes query tables in the two-line form the built-in wiki reads, converting the one-line form earlier versions wrote. See [Markdown differences](Markdown-differences#query-tables).

In VS Code, saving writes the file and does **not** commit — see [PowerWiki in VS Code](PowerWiki-in-VS-Code).
