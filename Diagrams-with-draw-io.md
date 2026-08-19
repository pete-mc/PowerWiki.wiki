# Diagrams with draw.io

PowerWiki can draw and edit [draw.io](https://www.drawio.com/) diagrams without leaving the wiki.

- **Create** — the **Diagram** button in the editor toolbar, or the `/Diagram` slash command.
- **Edit** — hover any diagram in the preview and choose **Edit diagram**, or use the zoom overlay's toolbar. It reopens exactly as drawn, not as a flat picture.

## How diagrams are stored

A diagram is saved into `.attachments` as `<name>-<revision>.drawio.png` and referenced with ordinary Markdown:

```markdown
![System Architecture](/.attachments/System-Architecture-lk9f2abc1234.drawio.png)
```

That file is a **real PNG carrying its own draw.io source in its metadata**, which is what lets one file serve every purpose: it renders in PowerWiki, in the built-in Azure DevOps Wiki, and in Word and PDF exports, while still reopening as a fully editable diagram. Nothing about the page is PowerWiki-specific — a wiki that stops using PowerWiki keeps working pictures.

## Sharing one diagram across pages

Reference the same diagram from as many pages as you like; editing it from any of them updates all of them. No more six stale copies of the same architecture diagram.

This works by **rewriting references**, not by overwriting the file, because the attachments API is create-only (see [Attachments](Attachments)). Each save writes a new revision and repoints every reference:

- The page open in the editor is updated in your draft buffer, so the change is part of *your* save rather than applied behind your back.
- Every other page referencing the diagram is rewritten and saved through the normal wiki API, and you are told how many pages changed.

Two consequences worth knowing:

- Editing a shared diagram commits to the other referencing pages, so it appears in **their** page history.
- Superseded revisions remain in `.attachments`.

## Keeping revisions down

Because a superseded revision can never be removed, PowerWiki avoids writing one it does not need: **saving a diagram you have not changed writes nothing at all.** Re-exporting an untouched diagram reproduces the stored bytes exactly, so the no-op is detected and the save skipped. Only a real edit creates a file.

## Privacy and network

The editor runs in an iframe on `embed.diagrams.net` and exchanges the diagram over `postMessage`. **Diagram content is not uploaded to diagrams.net.** The iframe loads only while the editor dialog is open — *viewing* a page that contains diagrams never contacts diagrams.net at all, because the stored diagram is just a PNG.
