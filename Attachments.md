# Attachments

Wiki attachments live in the wiki's `.attachments` folder and are ordinary files in your Git repository.

## Adding

- **Paste or drop** a file into any editor — it uploads and the reference is inserted.
- **Attachment picker** in the editor toolbar, for files already uploaded.

## The attachment manager

Browse everything in `.attachments`, with image previews, and copy a Markdown reference in one click.

## A constraint worth knowing

The Azure DevOps wiki attachments API is **create-only**. There is no update and no delete endpoint: a second upload to an existing name is rejected outright.

Two consequences:

- **Nothing can overwrite an attachment in place.** Features that appear to edit one — notably [draw.io diagrams](Diagrams-with-draw-io) — actually write a new revision and repoint the pages that referenced the old one.
- **Superseded files stay.** Azure DevOps never garbage-collects wiki attachments, and with no delete endpoint PowerWiki cannot either.

Doing better would need Git write access (`vso.code_write`), a scope PowerWiki deliberately does not request because adding it would force every installed organization to re-approve the extension.

To prune files, clone the wiki repository and delete them with Git:

```bash
git clone https://dev.azure.com/<org>/<project>/_git/<project>.wiki
```

In **VS Code** there is no such limit — the files are on disk, so attachments can be replaced normally.
