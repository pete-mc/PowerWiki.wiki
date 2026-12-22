# Using PowerWiki on a phone

*New in 2.0.* PowerWiki lays itself out from its own width, not the browser window's, so the same rules apply to Azure DevOps on a phone, a tablet, a narrow browser tab, and a narrow VS Code panel.

| Width | Layout |
|---|---|
| **Wide** (1100 px and up) | The page tree and the comments panel sit beside the page |
| **Medium** (760–1099 px) | The comments panel opens over the page. The tree stays beside it and can be collapsed; a breadcrumb above the title shows where the page sits |
| **Narrow** (under 760 px) | One column, with a bottom bar |

## Getting around

- **The bottom bar** has **Pages**, **Search**, **Comments** (where the host has comments) and **Edit**, within reach of a thumb. It slides away while you scroll down and comes back when you scroll up. *Upgrading: the ☰ and search icons that were at the top moved here.*
- **Pages** opens a sheet with a box to find a page by name (or pass the name to a full-text search), your **Favourites**, your **Recent** pages and the whole tree.
- **Favourites**: add or remove one from the page menu (**⋮**). Favourites and Recent (the last 12 pages) are yours alone, kept per wiki in Azure DevOps' extension data service as user-scoped documents. Nothing is written to the wiki, and no extra permission is needed. In VS Code they are kept in the workspace's state.
- **Breadcrumb**: a long one shortens to "… / parent / page"; tap **…** for the rest.
- Nothing scrolls the page sideways: code blocks and query tables scroll inside themselves.

## Reading

In the narrow layout a page is set up for a small screen. The wide layout, exports and the stored Markdown are unchanged.

- **Text** is a little larger, with spacing and line length for a narrow screen.
- **On this page** lists the page's headings in a sheet. Choosing one scrolls to it and puts it in the address, so the link can be shared.
- **Wide tables** (more than three columns, or too wide for the screen) show as one card per row. **Show as table** switches back. Query tables stay tables.
- **Diagrams** (Mermaid, query charts, work item trees, draw.io) fit the width. Tap one to open it full screen, then pinch to zoom and drag to pan.
- **Work item trees** without a `layout` show as a list, with **Show diagram** to switch.
- **Code blocks** have a large **Copy** button. Where copying is blocked, the code is selected so you can use the phone's own Copy.

The PowerWiki version is at the foot of the page menu (**⋮**).

## Editing a section

Monaco, the full editor, handles touch selection badly, so on a phone each heading has a small pencil. It opens just that section, from the heading to the next heading of the same or a higher level, in a plain text box where touch selection, autocorrect and dictation work as usual. A toolbar above the keyboard has bold, italic, a bulleted list, a task, a link, a heading and **Add photo**.

- **Save** puts the section back and saves the page like any edit. If someone else saved meanwhile, the two are merged and shown for review. The rest of the page is written back byte for byte.
- **Suggest instead** posts the change as a [suggested edit](Comments-and-suggestions#suggested-edits) rather than saving it.
- **Add photo** opens the camera where the phone offers it, and the file picker otherwise. Photos are shrunk on the phone to at most 2048 pixels on the long edge and stored as JPEG; a small image goes up as it is. Uploaded attachments cannot be deleted from the wiki, so take care what you choose.
- **Edit the whole page instead** continues in the full editor, keeping what you typed.

The pencils appear in the narrow layout, and in the medium layout on a touch screen (a phone on its side, a tablet).

## Reviewing and sharing

- **Comments** open as a full-width sheet, and the **Comment** / **Suggest edit** buttons for a selection stay above the keyboard. A long press selects text.
- **Needs your review** (from the Pages sheet) lists open suggestions and unanswered threads on your recent and favourite pages, with **Apply**, **Dismiss** and **Reply**.
- **Reactions**: 👍 and ❤️ on comments.
- **Share** uses the phone's share sheet where the frame allows it. Inside Azure DevOps it does not, so Share copies the link instead and says so.
- **Links survive sign-in.** A shared link carries its page in `?route=` as well as the `#` part, because Azure DevOps sign-in drops the `#` part. PowerWiki reads it and tidies the address.

## Known limits

- iPhone Safari has not been checked. The phone layout was verified with Chromium phone emulation and on a real Android phone.
- Task list checkboxes have larger tap targets on a phone; ticking one saves the page, as on a desktop.
