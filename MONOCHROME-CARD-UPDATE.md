# Theme-Aware Monochrome Card Refinement

Date: 2026-11-24

## What changed

Content cards use a shared monochrome palette that switches with the active theme. Dark mode uses charcoal surfaces with light ink; light mode uses white and light-gray surfaces with dark ink. Primary cards, inner cards, diagrams, data insets, text, and borders all derive from the same theme tokens so nested content does not remain dark after switching to light mode.

The opening hero/orbital profile and final contact/footer section retain their separately scoped visual treatment. Functional chart and diagram data encodings remain intact.

## Validation

The browser regression suite checks the computed theme-specific surface and ink colors, solid nested surfaces, absence of card gradients/shadows, protected footer treatment, and responsive overflow at 320, 390, 768, 1024, and 1440 CSS pixels.


## Primary-panel hover refinement

Full-size primary panels no longer change their surface, border, or shadow when the pointer passes over them. This applies to the large motion/learning panels and the named full-width dashboard, workbench, evidence, and architecture containers. Compact `.motion-mini` architecture panels retain their hover highlight, as do individual nested topic/reference/artifact cards and their controls. Scroll-triggered entrance reveals and the state animations inside the simulations are unchanged.

The browser regression now checks the large-panel hover state in both dark and light themes and confirms that compact motion panels retain their existing hover feedback.
