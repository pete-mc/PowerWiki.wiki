# Word export templates

*New in 1.4.0.* See [Export to Word and PDF](Export-to-Word-and-PDF) for the export itself.

Word exports can carry your own styling instead of PowerWiki's — cover page, headers, footers, fonts and heading styles.

## Choosing a template

In **Export**, with **Word (.docx)** selected:

| Choice | What it does |
| --- | --- |
| **PowerWiki styling** | The built-in look. Unchanged from earlier versions. |
| **Project template** | Offered when the wiki contains `/.attachments/powerwiki-template.docx`. |
| **Template file** | Pick a `.docx` or `.dotx` for this export only. |

To give a project a house style, commit your template to the wiki as
`/.attachments/powerwiki-template.docx`. It is a normal wiki attachment, stored
in the wiki's own Git repository like any other asset.

## Put the marker where the content goes

Type `{{PowerWikiContent}}` into the template at the point the wiki pages should
appear. Everything around it — cover page, headers, footers, page setup — is kept.

**A template without the marker still works**, but only its *styles* are used:
headings and body text adopt its fonts and colours, and its layout cannot come
across. If your cover page does not appear in the exported document, the marker
is missing.

## Notes

- Word sometimes splits a typed token across internal runs (when formatting or a
  spell-check boundary falls inside it). PowerWiki accounts for that, so the
  marker is still found if Word has broken it up.
- Headings map to the template's built-in `Heading 1…6` styles, so a template
  that restyles those restyles the export.
- PDF export is unaffected; it prints the rendered page.
