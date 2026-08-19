# History and versions

Open **History** from the page menu.

## What you get

- **Every revision** of the page, from the wiki repository's Git commits, newest first, with author, date and commit message.
- **Side-by-side diff** in a Monaco diff editor — either the changes made *by* a revision, or that revision compared *against* the current page.
- **Restore** any revision. Restoring goes through the normal save path, so it becomes a new commit rather than rewriting history.

## History survives renames

This is where PowerWiki differs most from the built-in experience.

Azure DevOps' commits API has no `git log --follow`. Ask for a renamed page's history and you get only the rename commit and whatever came after; ask for the old path and you get nothing, because that path no longer exists at the branch tip. A renamed page therefore *looks* like it has no past, and its older revisions cannot be restored.

PowerWiki reconstructs the whole history. A rename commit records both halves of the move, so when a path's own history runs out PowerWiki reads the rename off the oldest commit, takes the previous path, and continues under it — pinned to the commit just before the rename, which is the last point where the old path existed. It repeats for pages renamed more than once, with a cap and a cycle guard.

Each revision carries the path that was valid at its own commit, which is what lets restore fetch the right file: a pre-rename revision is read from the pre-rename path.

**Cost:** pages that were never renamed pay nothing. Each rename hop costs two extra requests, and only when the walk actually reaches the commit that performed it.

## In VS Code

The VS Code extension uses `git log --follow` directly, so a renamed page keeps its whole history there too.
