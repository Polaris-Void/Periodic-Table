<div align="center">

<img src="PREVIEW.png" alt="Periodic Table — the interactive table in English, all 118 elements in view" width="100%">

English | [فارسی](README.FA.md)

**All 118 elements in a single HTML file — a living Bohr atom for every one of them, a temperature simulator, Persian & English, dark & light, 100% offline.**

Periodic Table packs the complete periodic table into one ~282 KiB `index.html`: every element with its data in both languages, an animated Bohr model whose nucleus and shells you can inspect, a 0–6000 K temperature slider that recolours every symbol by its phase of matter, category and phase filters, a forgiving bilingual search, and a fully mirrored English ⇄ فارسی interface. There is no build step, no dependency, no account and no telemetry — the fonts and the data travel inside the file, so it runs forever from a double-click: on a desktop, on a phone, from a USB stick, in airplane mode.

**V6 · 118 elements · ≈282 KiB**

[![offline 100%](https://img.shields.io/badge/offline-100%25-0b7d72)](#privacy--permissions)
[![one HTML file](https://img.shields.io/badge/file-one%20HTML-2dd4bf)](#run-it)
[![no telemetry](https://img.shields.io/badge/telemetry-none-0b7d72)](#privacy--permissions)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-2ea44f)](#how-it-works)
[![Persian and English](https://img.shields.io/badge/i18n-fa%20%C2%B7%20en-d4a72c)](#features)
[![Apache 2.0 license](https://img.shields.io/badge/license-Apache--2.0-blue)](#license)

**▶ [Open online](https://polaris-void.github.io/Periodic-Table/#lang=en)** · **⬇ [Download Periodic-Table.html (V6)](https://github.com/Polaris-Void/Periodic-Table/releases/download/V6/Periodic-Table.html)** · [Features](#features) · [Run it](#run-it) · [Usage](#usage)

</div>

---

Mendeleev left gaps in his table for elements nobody had seen yet — and was right. This table leaves no gaps: hydrogen to oganesson, all 118 known elements, each one a door. Hover and it introduces itself; click and its atom starts turning in front of you.


## Dark & light

Both themes, side by side — your choice, remembered.

<p align="center"><img src="PREVIEW-THEMES.png" alt="Dark and light themes" width="100%"></p>

## Why a periodic table in a single file?

Most interactive tables are tenants of somebody else's infrastructure: a CDN for the framework, a font service, an analytics script, a server that may not exist in five years. Periodic Table takes the opposite bet — everything it will ever need was decided the moment you downloaded it.

<table width="100%">
<thead><tr><th align="left"></th><th align="left">A typical web table</th><th align="left">Periodic Table</th></tr></thead><tbody>
<tr><td align="left">Internet</td><td align="left">needed on every visit</td><td align="left">never — data and fonts are inside the file</td></tr>
<tr><td align="left">Installation</td><td align="left">account, store, or a build pipeline</td><td align="left">double-click one file</td></tr>
<tr><td align="left">The atom</td><td align="left">a static picture, if anything</td><td align="left">a live Bohr model for all 118 elements</td></tr>
<tr><td align="left">Temperature</td><td align="left">a fixed &quot;state at room temperature&quot; column</td><td align="left">drag 0–6000 K and watch phases change</td></tr>
<tr><td align="left">Persian</td><td align="left">absent, or a machine-translated afterthought</td><td align="left">native RTL, Persian names, digits and search</td></tr>
<tr><td align="left">Privacy</td><td align="left">analytics by default</td><td align="left">network requests are blocked by the file&#x27;s own CSP</td></tr>
<tr><td align="left">Lifespan</td><td align="left">dies with its server</td><td align="left">runs as long as browsers do</td></tr>
</tbody></table>


Put `index.html` on a flash drive, e-mail it to yourself, bury it in an archive for a decade — open it, and it works.

## What makes it different

- **Every element has a living atom.** Click any tile and a Bohr model starts turning: protons and neutrons packed into the nucleus of a sample isotope (sunflower packing, exact counts), electrons orbiting in shells K–Q — alternating direction, slower the further out, with motion trails and a category-coloured glow. Hover or tap a shell — on the canvas or on its chip — to isolate it; pause the motion, or run it from 0.2× to 3× speed.
- **Temperature is a slider, not a footnote.** Drag from 0 K to 6000 K (or tap *Room* for 298 K) and every symbol in the table recolours by phase at 1 atm — solid, liquid, gas, unknown. Mercury melts, bromine boils, tungsten holds out almost to the end. Inside each element's dialog, a phase-versus-temperature bar shows exactly where your chosen temperature falls.
- **Search that forgives — in two scripts.** Type a name in English or Persian, a symbol, or an atomic number in Latin, Persian (۷۹) or Arabic (٧٩) digits. Persian text is normalized before matching (Arabic ي/ك, آ/أ/إ, ZWNJ, diacritics), spelling variants work (`aluminum`, `cesium`, `sulphur`), and if nothing matches well, a bounded Damerau–Levenshtein pass still finds `gld` → Gold. Suggestions rank live; `↑`/`↓` browse them, `Enter` opens the best match.
- **Each category has its own physics-flavoured effect.** Hover a tile: noble gases glow like plasma, alkali metals spark, alkaline earths rise like embers, transition metals take a metallic sheen, metalloids scan like a circuit, halogens vaporise and crystallise, actinides radiate, the unknown elements glitch — and anything currently liquid fills with waves. It can all be switched off in Settings for low-power devices.
- **Persian and English are first-class, not translations.** The app boots in English and dark; one tap (or `L`) flips the whole interface — direction (LTR ⇄ RTL), numerals, element names, labels, ARIA text and the document title — while the table itself keeps its universal left-to-right order, because that is how chemistry is read. Your choice is remembered.
- **Honest about what is not known.** Where science has no answer, the table says "Unknown" instead of guessing: phases for Z ≥ 100, missing melting points, electron configurations for Z ≥ 104 marked *(estimated)*, bracketed masses like `[98]` for elements with no standard atomic weight. Ten elements known since antiquity say exactly that, instead of inventing a discovery year.

## Features

- **All 118 elements** in the standard 18-group × 7-period layout, with group/period labels, the lanthanide (57–71) and actinide (89–103) series below, and ☢ marking the 37 radioactive elements
- **Hover / focus info card** in the table's empty centre — symbol, both names, category, phase at the current temperature, electron configuration and a fact; it exists only while the pointer (or keyboard focus) is on a tile, with zero layout shift
- **Element dialog** with 20 data fields: atomic number, symbol, atomic mass, Persian and English names, category, group, period, block, phase at standard conditions, Pauling electronegativity, discovery year, melting and boiling points (K and °C), density (g/cm³, or g/L for gases), first ionization energy, electron affinity, molar heat capacity, electron configuration, electrons per shell, and the sample-isotope nucleus — plus applications, a "Did you know?" fact, and a phase-versus-temperature bar
- **Interactive Bohr atom** — animated canvas model, inspectable shells and nucleus, play/pause, 0.2×–3× speed, reduced-motion aware
- **Temperature simulator** — 0–6000 K slider with K/°C readout and a room-temperature (298 K) reset; symbol colours follow the phase everywhere, including the hover card
- **Filters that combine** — 11 category chips (hover to preview, click to pin) × 5 phase chips (solid / liquid / gas / unknown / synthetic) × live search, with a matching-element counter; non-matches dim instead of disappearing, so the table's shape is never lost
- **Bilingual smart search** — names in both languages, symbols, atomic numbers in three digit sets, normalized Persian, spelling variants, typo-tolerant suggestions with full keyboard navigation
- **English ⇄ فارسی** — complete RTL/LTR mirroring, Persian digits, Vazirmatn typography embedded in the file (weights 400/600/800, split by script)
- **Dark & light themes** — exactly two, dark by default, crossfading smoothly; the device's preference is never consulted
- **Settings that persist** — element names on tiles, atomic masses, category effects, background motion; one-tap reset
- **Help sheet with a live self-check** — interactions, shortcuts, about, sources, and four checks run on the spot (118 elements, embedded font, shell electrons summing to Z, configurations for all)
- **Deep links** — language and open element live in the URL hash: `#lang=fa&el=79` opens gold, in Persian
- **Responsive** — container-query-sized tiles from a 4K desktop to a small phone; a *Fit whole table* mode squeezes all 18 columns onto narrow screens, and the dialog stacks vertically on mobile
- **Accessible** — real buttons with labels, `aria-pressed` chips, listbox suggestions, live regions, focus-visible states, 44 px touch targets, `prefers-reduced-motion` support, and a bilingual no-JavaScript message

## The eleven categories

Colour is information here: a tile's border, glow and hover effect all speak its category, while the symbol's colour speaks its phase at the chosen temperature.

<table width="100%">
<thead><tr><th align="left">Category</th><th align="left">Elements</th><th align="left"></th><th align="left">Category</th><th align="left">Elements</th></tr></thead><tbody>
<tr><td align="left">Alkali metal</td><td align="left">6</td><td align="left"></td><td align="left">Halogen</td><td align="left">5</td></tr>
<tr><td align="left">Alkaline earth metal</td><td align="left">6</td><td align="left"></td><td align="left">Noble gas</td><td align="left">6</td></tr>
<tr><td align="left">Transition metal</td><td align="left">38</td><td align="left"></td><td align="left">Lanthanide</td><td align="left">15</td></tr>
<tr><td align="left">Post-transition metal</td><td align="left">8</td><td align="left"></td><td align="left">Actinide</td><td align="left">15</td></tr>
<tr><td align="left">Metalloid</td><td align="left">6</td><td align="left"></td><td align="left">Unknown properties</td><td align="left">6</td></tr>
<tr><td align="left">Nonmetal</td><td align="left">7</td><td align="left"></td><td align="left"><strong>Total</strong></td><td align="left"><strong>118</strong></td></tr>
</tbody></table>


Lanthanum, actinium, lutetium and lawrencium carry group 3; the other f-series elements honestly show "— (f-series)" instead of a group number the standards don't give them. Lutetium and lawrencium are d-block; the rest of the two lower rows are f-block.

## Run it

Three ways, in order of simplicity:

1. **Just open it.** Download `index.html` and double-click — that's the whole app.
2. **Serve it locally.**
   ```bash
   git clone https://github.com/Polaris-Void/Periodic-Table.git
   cd Periodic-Table
   python3 -m http.server 8000
   # → http://localhost:8000
   ```
3. **GitHub Pages.** Settings → Pages → deploy from the `main` branch root; the repo needs nothing else — no workflow, no config.

<details>
<summary>No install — the ten-second path</summary>

Take `index.html` straight from this repository (the *Code* button → *Download ZIP*, or save the raw file), double-click it, and you are in. No internet connection is needed after the file is on your machine — the data and the fonts travel inside it. It also runs from `file://`, off a USB stick, or on a phone.
</details>

## Usage

<table width="100%">
<tr><th align="center">English — LTR</th><th align="center">فارسی — RTL</th></tr>
<tr>
<td align="center"><img src="PREVIEW.png" alt="Periodic Table in English, the full table in view" width="100%"></td>
<td align="center"><img src="PREVIEW.FA.png" alt="جدول تناوبی به فارسی، جدول کامل در نما" width="100%"></td>
</tr>
</table>

**Interactions**

<table width="100%">
<thead><tr><th align="left">Input</th><th align="left">Action</th></tr></thead><tbody>
<tr><td align="left">Hover / focus a tile</td><td align="left">Category effect + info card in the centre (only while you stay on the tile)</td></tr>
<tr><td align="left">Click / tap a tile</td><td align="left">Full details and the Bohr atom</td></tr>
<tr><td align="left">Hover a category chip</td><td align="left">Temporary preview of that category</td></tr>
<tr><td align="left">Click a chip, or a 57–71 / 89–103 series button</td><td align="left">Pin that category filter (click again to release)</td></tr>
<tr><td align="left">Phase chips</td><td align="left">Filter by solid / liquid / gas / unknown / synthetic at the current temperature</td></tr>
<tr><td align="left">Temperature slider</td><td align="left">Recolour every symbol by phase; *Room* returns to 298 K</td></tr>
<tr><td align="left">Click the nucleus or a shell in the dialog</td><td align="left">Inspect that shell</td></tr>
<tr><td align="left">Prev / Next in the dialog</td><td align="left">Walk the table element by element</td></tr>
<tr><td align="left">Click outside a dialog</td><td align="left">Close it</td></tr>
</tbody></table>


**Keyboard**

<table width="100%">
<thead><tr><th align="left">Key</th><th align="left">Action</th></tr></thead><tbody>
<tr><td align="left"><code>/</code></td><td align="left">Jump to search</td></tr>
<tr><td align="left"><code>Enter</code></td><td align="left">Open the best search match</td></tr>
<tr><td align="left"><code>↑</code> / <code>↓</code></td><td align="left">Browse search suggestions</td></tr>
<tr><td align="left"><code>T</code></td><td align="left">Toggle theme (dark ↔ light)</td></tr>
<tr><td align="left"><code>L</code></td><td align="left">Switch language (en ↔ fa)</td></tr>
<tr><td align="left"><code>H</code> or <code>?</code></td><td align="left">Help &amp; shortcuts</td></tr>
<tr><td align="left"><code>S</code></td><td align="left">Settings</td></tr>
<tr><td align="left"><code>←</code> / <code>→</code></td><td align="left">Previous / next element in the dialog (direction-aware in RTL)</td></tr>
<tr><td align="left"><code>Esc</code></td><td align="left">Close dialogs; otherwise clear search, then the pinned category, then the phase filter</td></tr>
</tbody></table>


**Deep links** — share exactly what you see: `index.html#lang=en&el=26` opens iron in English, `index.html#lang=fa&el=79` opens gold (طلا) in Persian. The hash updates as you browse, without adding history entries.

## How it works

1. **Pre-paint boot** — a tiny script in `<head>` stamps the stored theme and language onto `<html>` before first paint: no flash of wrong colours or wrong direction. Defaults are dark and English.
2. **One data table, everything derived** — the 118 elements live in a compact pipe-delimited table (symbol, both names, mass, category, melting/boiling points, electronegativity, discovery year, density, ionization energy, electron affinity, molar heat, applications and a fact in both languages). Position, group, period and block are computed from the atomic number; electron configurations are built by the Aufbau order with a 20-element exception table (Cr, Cu, Pd, Au, Lr…) and rendered in noble-gas notation with superscripts; shells are summed from the configuration, so Σ electrons = Z by construction.
3. **Built once, delegated events** — all 118 tiles are created in a single `DocumentFragment`; hover, click and focus are handled by delegation on the table, so filtering and language switches never rebuild the DOM — they toggle classes and text.
4. **Search index** — normalized English/Persian names, squashed forms (spaces, hyphens, apostrophes removed) and spelling variants are indexed once; scoring favours exact atomic number, then exact name, exact symbol, prefixes and substrings, with a bounded optimal-string-alignment (Damerau–Levenshtein) fallback for typos. Suggestion rendering and temperature updates are throttled through `requestAnimationFrame`.
5. **Phase engine** — phase at temperature *T* is decided from melting/boiling points at 1 atm (unknown for Z ≥ 100 or where no melting point is known; carbon and arsenic sublimation is labelled as such). Only tiles whose phase actually changed get their class touched.
6. **The Bohr renderer** — a plain 2D canvas, device-pixel-ratio aware (capped at 2). The nucleus is pre-rendered once per element as a sprite — protons and neutrons in sunflower packing — and electrons are a single glow sprite stamped along each shell, so a frame is mostly `drawImage`. The loop runs only while the dialog is open, playing, and the tab is visible; a `ResizeObserver` re-lays-out the atom when the dialog changes size.
7. **Container-query geometry** — tile size, type and the centre card are all in `cqw` units, so the whole table scales as one drawing; below 1040 px a fit mode trades names and masses for all 18 columns on screen.
8. **i18n pass** — one dictionary, one `applyLang` sweep: every label, digit format, tooltip, ARIA string and the document title re-render in place. The table grid itself stays LTR in both languages.
9. **Splash, toasts, self-check** — a brief splash that leaves once fonts settle (450 ms minimum, 900 ms cap, skipped under reduced motion), toast notifications for settings resets and runtime errors, and a help sheet that verifies its own data live. A QA hook, `window.__PT`, exposes `version`, `count()`, `get(z)`, `open(z)`, `search(q)`, `check()`, `lang()`, `theme()` and `cfg()` in the console.

## Data & sources

- **Applications, facts and thermal data** (melting/boiling points) — hand-curated in both languages.
- **Density, first ionization energy, electron affinity, molar heat capacity** — the open Periodic-Table-JSON dataset (via Wikipedia).
- **Atomic masses** — standard values; elements with no standard atomic weight show the mass number of their most stable isotope in brackets, e.g. `[98]` for technetium.
- **Electron configurations** — derived by the Aufbau principle with known exceptions; for Z ≥ 104 they are predictions and are labelled *(estimated)*.
- **Typeface** — [Vazirmatn](https://github.com/rastikerdar/vazirmatn) by Saber Rastikerdar, embedded as WOFF2.

Scientific honesty notes: the Bohr model is a schematic — shell radii and electron speeds are for legibility, not to scale, and the nucleus shows one sample isotope. Phases are computed from melting/boiling points at 1 atm only, so pressure effects and allotropes are out of scope. Where a value is unknown, the dialog says so rather than filling the gap with a plausible number.

## Project structure

```
Periodic-Table/
├── index.html       ← the whole app (~282 KiB — data + fonts embedded, runs offline)
├── README.md        ← this file (English)
├── README.FA.md     ← its Persian twin
├── PREVIEW.png          ← hero image — English interface
├── PREVIEW.FA.png       ← hero image — Persian interface
├── PREVIEW-THEMES.png   ← dark & light themes side by side (English UI)
├── PREVIEW-THEMES.FA.png ← dark & light themes side by side (Persian UI)
├── SECURITY.md      ← security policy & legal disclaimer
└── LICENSE          ← Apache License 2.0
```

Inside, the single file is organised in labelled sections:

```
index.html
├── <head> boot script        # theme + language stamped before first paint
├── embedded Vazirmatn        # 6 @font-face blocks (400/600/800 × Persian/Latin subsets)
├── <style> design system     # tokens, aurora, ink shadows, category FX, responsive, reduced-motion
├── markup                    # topbar · toolbar (search · phases · temperature) · legend · table · dialogs
└── <script>
    ├── element data (RAW) + mass numbers + categories + i18n dictionary
    ├── derivation            # placement · configurations · shells · blocks
    ├── state · settings · theme
    ├── table build (once) · legend · phase chips
    ├── filtering & search    # normalization · scoring · fuzzy suggestions
    ├── hover preview card · language switch
    ├── Bohr model            # canvas renderer · shells · nucleus sprite
    ├── element dialog · phase bar · hash deep links
    ├── help sheet (self-check) · settings sheet · keyboard map
    └── init · splash · QA hook (window.__PT)
```

## Privacy & permissions

Periodic Table makes **no network requests** — and cannot: a strict Content-Security-Policy (`default-src 'none'`, `connect-src 'none'`, `frame-src 'none'`, `object-src 'none'`, `base-uri 'none'`, `form-action 'none'`) is baked into the document, with `referrer: no-referrer` on top. The only outward link is the GitHub icon, which opens the author's profile in a new tab when *you* click it. No cookies, no accounts, no analytics, no service worker.

Three keys live in `localStorage`, all on your device, all clearable at any time:

<table width="100%">
<thead><tr><th align="left">Key</th><th align="left">What lives there</th></tr></thead><tbody>
<tr><td align="left"><code>ptable.theme</code></td><td align="left">your theme choice — <code>dark</code> or <code>light</code></td></tr>
<tr><td align="left"><code>ptable.lang.v2</code></td><td align="left">your language choice — <code>en</code> or <code>fa</code></td></tr>
<tr><td align="left"><code>ptable.cfg</code></td><td align="left">settings — names, masses, category effects, background motion (on/off)</td></tr>
</tbody></table>


*(The badges at the top of this README are images served by shields.io when you read it on GitHub; the app itself loads nothing.)*

## Requirements

- Any modern browser with JavaScript — desktop or mobile. No WebGL, no internet, no keyboard required; every feature is reachable by touch.
- Nothing else. If the file opens, it works.

## FAQ

**Does it really work with no internet?**
Yes — the CSP blocks every outbound request by design, and the app still works, because the data, fonts, styles and code are all in the one file. Try it in airplane mode.

**Why does it open in English and dark?**
Those are the fixed defaults — the app never guesses from your device. Switch once with `L` / `T` (or the buttons) and your choice is remembered; a `#lang=fa` deep link also wins over the stored choice.

**What do the symbol colours mean?**
Phase at the temperature you selected: pale for solid, blue for liquid, pink for gas, grey for unknown. The tile's border and glow show its category instead. Drag the temperature slider and watch the table melt and boil.

**Why do some elements say "Unknown"?**
Because that is the truth: for the heaviest elements the phase, melting point or electronegativity has never been measured. The table would rather admit it than print a confident guess — and predicted values are labelled *(estimated)*.

**What is the number in brackets, like `[98]`?**
Elements with no standard atomic weight show the mass number of their most stable (longest-lived) isotope instead — the same isotope whose protons and neutrons you see in the Bohr nucleus.

**Is the Bohr model to scale?**
No — it is the classic schematic: exact electron counts per shell and exact proton/neutron counts, drawn at readable sizes and speeds. Real atoms are mostly empty space; this one is mostly clarity.

**Can I search in Persian while the interface is English (or the reverse)?**
Yes. Search is bilingual regardless of interface language — names in both scripts, symbols, and atomic numbers in Latin, Persian or Arabic digits, with typo tolerance.

**The table is too small / I have to scroll sideways on my phone.**
Tap *Fit whole table* (it appears on narrow screens) to squeeze all 18 columns in; names and masses hide in that mode, and tapping any tile still opens full details. Tap again to return to the roomy, scrollable table.

**Can I use it in my own project or classroom?**
Yes — Apache-2.0. Embed it, fork it, put it on the classroom USB stick. That is what the single file is for.

**Why one HTML file?**
Because a reference you cannot open is not a reference. One file, no build, no server, no ceremony — mail it, fork it, host it anywhere, open it in 2040.

## Security

Found a vulnerability? Please report it through the [Issues](https://github.com/Polaris-Void/Periodic-Table/issues) tab with details and reproduction steps. See [SECURITY.md](SECURITY.md) for the full policy and disclaimer.

## Acknowledgements

- **[Vazirmatn](https://github.com/rastikerdar/vazirmatn)** by Saber Rastikerdar — the single voice of Periodic Table, Persian and Latin alike.
- **Periodic-Table-JSON** (via Wikipedia) — density, ionization energy, electron affinity and molar heat capacity.
- **Dmitri Mendeleev**, who saw the pattern; **Niels Bohr**, whose atom still turns in every dialog — bohrium (107) keeps his name in the table itself.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
