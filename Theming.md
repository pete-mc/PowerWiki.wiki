# Theming

PowerWiki follows the active Azure DevOps theme. There is no separate PowerWiki theme setting, and there is deliberately no theme switcher — if your organization has a custom theme, PowerWiki wears it.

## How it works

The UI is styled through `--pw-*` design tokens that map onto the host's own CSS variables, such as `--background-color`, `--text-primary-color` and `--communication-foreground`. Anything the host restyles, PowerWiki inherits.

## Light or dark, without matching theme names

Some components need a binary decision — Monaco has to pick `vs` or `vs-dark`, and Mermaid has to pick a light or dark diagram theme. PowerWiki infers light or dark from the **luminance of the host's CSS variables** rather than matching known theme names, so custom and future Azure DevOps themes work without a code change.

When Azure DevOps raises a theme change event, the Markdown preview re-renders Mermaid diagrams in the matching theme.

## Diagrams and exports

draw.io diagrams are stored with an **opaque white background** rather than transparency. A transparent export lets whatever is behind it bleed through, which is illegible for dark strokes on a dark theme and in the zoom overlay's dark backdrop. Baking the background in makes the stored file self-contained, so it looks the same in both themes, in Word and PDF exports, and in the built-in wiki — one file, shared by every reader.
