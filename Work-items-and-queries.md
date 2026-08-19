# Work items and queries

PowerWiki adds read-only Azure Boards rendering on top of ordinary wiki Markdown. All of it stays readable as plain text in the built-in wiki — nothing here needs a proprietary page format.

## Work item badges

Write a work item reference and it renders as a rich badge showing the type, title and state:

```markdown
Fixed in #1234.
```

Clicking a badge opens the native Azure DevOps work item form.

> `#1234` is deliberately *not* treated as a heading, even though PowerWiki otherwise accepts headings without a space after the hashes. See [Markdown differences](Markdown-differences).

## Embedded query tables

Embed a saved query by ID and its results render inside the page:

```markdown
::: query-table 9a0fb95d-55b7-4fd3-af6b-30b8921ada61 :::
```

- The query runs in the current project and renders up to **200** matching work items.
- The table includes a link to open the query in the native Azure DevOps query experience.
- It is PowerWiki UI, because Azure DevOps does not expose its built-in query grid as a reusable extension control.

Query tables come across in Word and PDF exports.

## Identity mentions

Azure DevOps stores a mention as `@<identity-guid>` and resolves the name at render time. PowerWiki does the same, so mentions read as `@Ada Lovelace` rather than a raw GUID, and group mentions drop the `[project]\` scope prefix the platform adds.

The lookup goes through the host's **identity service contribution** — the service behind the Azure DevOps people picker — rather than the Identities or Graph REST APIs. The host performs it in the parent frame under your own session, so **PowerWiki requests neither `vso.identity` nor `vso.graph`**. That matters operationally: adding a scope parks every installed copy of the extension at "Pending review" until an administrator re-approves it.

An identity that cannot be resolved — a deleted user, or a host without the service — renders as a neutral `@unknown user` chip with the GUID on hover, never as the raw tag. The stored Markdown is never rewritten.

## The other direction

Wiki pages can also be read *from* a work item, in a Power Wiki tab on the form. See [Power Wiki on work items](Power-Wiki-on-work-items).
