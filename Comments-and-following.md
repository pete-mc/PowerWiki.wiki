# Comments and following

Both features use Azure DevOps' own services, so they behave exactly as the built-in wiki does — and both are **absent in VS Code**, because neither lives in the repository.

## Comments

Open the comments panel from the page header, which shows the current comment count.

- Read and add page comments, with replies and **Resolve**.
- Comments are stored by the Azure DevOps comments service, not in your wiki's Git repository, so they are shared with the built-in wiki rather than duplicated.

*New in 2.0:* comments on selected text, suggested edits, reactions and **Needs your review**. See [Comments and suggestions](Comments-and-suggestions).

## Following a page

**Follow** subscribes you to changes on the page, using the same Azure DevOps notification subscriptions the built-in wiki uses. You get the same emails, managed in the same place, and following in one experience is reflected in the other.

This is what the `vso.notification_write` scope is for.

## Identity mentions

`@<identity-guid>` in page text renders as the person's display name, matching the built-in wiki. See [Work items and queries](Work-items-and-queries#identity-mentions) for how that resolution works without extra permissions.
