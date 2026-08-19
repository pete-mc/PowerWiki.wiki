# Editing pages

Open **Edit page** from the page menu, or press the edit action on any page.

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

Heading 1–3 · Bold · Italic · Inline code · Code block · Quote · Bulleted list · Numbered list · **Table** · Link · **Work item reference** · **Diagram** · **Query table**

`/Diagram` opens the draw.io editor; `/Query table` inserts the embedded-query syntax.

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

Saving commits to the wiki's Git repository through the Azure DevOps Wiki API, using ETag-based concurrency so a conflicting change is reported rather than silently overwritten.

In VS Code, saving writes the file and does **not** commit — see [PowerWiki in VS Code](PowerWiki-in-VS-Code).
