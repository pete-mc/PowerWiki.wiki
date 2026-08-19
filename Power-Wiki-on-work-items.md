# Power Wiki on work items

*New in 1.4.0. Azure DevOps only — there are no work items in VS Code.*

For the other direction — work items rendered **on a wiki page** — see [Work items and queries](Work-items-and-queries).

Every work item gains a **Power Wiki** tab beside Details, History and Links,
showing the wiki pages linked to that item.

## What you can do

- **Read the page in full** — Mermaid diagrams, math, callouts, work item badges
  and query tables all render, exactly as in the Power Wiki hub.
- **Edit and save** it without leaving the work item.
- **Switch between linked pages** from the rail on the left, which replaces the
  page tree on this surface.
- **Link a page** with **Add**: search the wiki, pick a page. The link is added
  to the open work item and is kept when you save it, like any other change —
  so an accidental link is undone by discarding the work item.

## The links are Azure DevOps' own

PowerWiki reads and writes the product's own **Wiki Page** links — the same ones
listed on the work item's **Links** tab. Nothing proprietary is stored, and a
page linked from either place shows up in both.

Removing a link is left to the **Links** tab, which already owns it for every
link type. **Manage links…** in the rail takes you there.

## Permissions

**No additional permissions are required.** Linking goes through the work item
form itself, acting as you, rather than through the extension's own API access.
PowerWiki still asks only for *read* access to work items, so upgrading to 1.4.0
needs no re-authorisation by an organization administrator.

## If the tab is empty

The rail says so and offers **Add**. A work item with no linked wiki pages is the
normal starting state.
