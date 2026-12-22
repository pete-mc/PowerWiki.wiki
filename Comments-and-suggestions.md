# Comments and suggestions

*New in 2.0.* Comment on the exact words you mean, suggest a change instead of making it, and work through what is waiting for you. Everything here is an ordinary Azure DevOps wiki page comment: there is **no new permission** and nothing is stored outside Azure DevOps. All of it is **absent in VS Code**, because comments are service state, not files.

Page-level comments and following are on [Comments and following](Comments-and-following).

## Comments on selected text

Select text in the page view and a **Comment** button appears beside it. Your comment is posted as a normal page comment and the passage is highlighted on the page.

- **Click a highlight** to open its thread; click a thread's quote in the comments panel to scroll to the passage.
- **Replies** work as on any comment.
- **Resolve and Reopen.** Azure DevOps lets only a comment's creator change its state, so **Resolve** and **Reopen** appear on threads you started. Resolved threads collapse under **Resolved** and their highlights disappear.
- **After the page is edited**, PowerWiki looks for the passage again: the exact text with its surroundings, then the exact text alone, then a close match under the same heading. A lightly reworded passage keeps its comment. If the passage has gone, the thread is listed under **Detached comments** rather than lost.
- A selection inside a table or a Mermaid diagram comments on the whole table or diagram. Very long selections are stored up to 1,000 characters.

### What is stored

The comment is readable Markdown: the passage as a block quote, your text, and one hidden line saying where the passage is.

```markdown
> the deployment runs nightly

Is this still true after the move to the new cluster?

[pw-anchor]: # "eyJ2IjoxLCJleGFjdCI6InRoZSBkZXBsb3ltZW50IHJ1bnMgbmlnaHRseSJ9"
```

The last line is a Markdown *link reference definition* that nothing refers to, so it renders as nothing. It holds the selected text, a little context either side, the nearest heading and the page version. In the built-in wiki the comment shows the quote and your text; the passage is not highlighted there. See [Markdown differences](Markdown-differences#hidden-markers).

## Suggested edits

Anyone who can comment on a page can suggest a change to it; anyone who can edit it applies or dismisses the suggestion.

1. **Suggest.** Choose **Suggest edit** in the page menu (**⋮**), or select text and choose **Suggest edit** beside **Comment**. The Markdown editor opens in *suggestion mode*: it takes a one-line summary, and its button is **Submit suggestion**. Nothing is saved to the page.
2. **Review.** The suggestion appears in the comments panel as a **Suggested change** card: the summary and a compact diff, with changed words highlighted. **View full diff** opens a large side-by-side diff.
3. **Apply** merges the suggestion with the page as it is now, so changes saved since are kept, and shows you the result. **Save page** saves it through the normal conditional save. If the suggestion overlaps a later change, the editor opens with the conflicts marked and saving waits until they are resolved. The thread is then answered **Applied**.
4. **Dismiss** asks for an optional reason and answers the thread **Dismissed**.

Applying never saves on its own. Only a comment's creator can resolve it in Azure DevOps, so applying or dismissing someone else's suggestion leaves it active in the service; PowerWiki treats a thread answered **Applied** or **Dismissed** as settled and moves it under **Resolved**. Its author can still resolve it properly.

### What is stored

A suggestion is a comment holding the summary, the change as a unified diff, and two hidden lines (`[pw-anchor]` and `[pw-suggestion]`). In the built-in wiki it reads as a comment with a diff, which anyone can apply by hand.

A suggestion is at most 20,000 characters. A change whose diff alone is larger is refused: make it as an edit instead.

## Reactions

Comments take 👍 and ❤️ reactions, with counts, through Azure DevOps' own comment reactions. A reaction the service refuses is rolled back.

## Needs your review

**Needs your review** lists open suggestions and unanswered threads on the pages you visited recently and your favourites (up to 15, loaded only when you open it). Each has **Apply**, **Dismiss** and **Reply**; Apply is the same merge review as above. Open it from the Pages sheet on a phone or from the page menu (**⋮**). It is hidden where comments are not available.

## On a phone

The comments panel opens as a full-width sheet, and the **Comment** / **Suggest edit** buttons for a selection stay above the on-screen keyboard. A section edit can be posted as a suggestion with **Suggest instead**. See [Using PowerWiki on a phone](Using-PowerWiki-on-a-phone).
