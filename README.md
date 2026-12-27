# Periodic Table / جدول تناوبی

Single-file, bilingual (English default / فارسی), 100% offline interactive periodic table — open `index.html` in any modern browser. No installation, no network requests, ready to run from a USB stick.

## This revision (v2.1)

- Hover-only info card: the centre card is fully hidden by default and appears smoothly (opacity/visibility/transform transition, `pointer-events:none` when hidden — zero layout shift) only while the pointer is on an element tile.
- Default language is now English (`lang="en"`, `dir="ltr"`); switching to Persian flips the whole UI to RTL. App name is exactly «جدول تناوبی» / "Periodic Table" everywhere.
- "Random element" feature fully removed (button, R shortcut, hints, code).
- Settings panel rebuilt to be compact and content-fitted (was stretched with empty space).
- Search hardened: name/symbol/atomic-number search in both languages, Persian/Arabic digit input, fuzzy matching, suggestion keyboard navigation, and an Enter-key focus bug fixed (the same keypress no longer activates the dialog's prev button).
- Scientific data verified against IUPAC/CRC/RSC sources: Tc → [98], Ni b.p. → 3186 K, Li b.p. → 1615 K, Mt/Ds/Rg/Cn classified as transition metals (d-block, 104–112).
- 100% offline chip retained; CSP blocks all external requests.

## QA hook

Open the console: `__PT.check()` — element count, embedded font, shell sums, electron configurations.
