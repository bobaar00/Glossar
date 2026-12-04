# Glossar – project notes

Prototype for a bookbinding terminology website ("Terminologiedatenbank rund um Buch und Buchbinden"), built from the Figma file "Glossary" and published with GitHub Pages. Designer: Aaron (new to GitHub – explain Git steps in plain language).

## Folder
- **index.html** – the whole site in one self-contained file (HTML, CSS, JS, icons and map engine all inline). Always edit this file in place.
- **GerstnerProgrammFSLWeb-Regular.woff2** – Regular web font loaded by index.html. There is no web Medium: Medium uses the installed desktop font, otherwise Regular with a slight text-stroke.
- Git repository: github.com/bobaar00/Glossar · live at https://bobaar00.github.io/Glossar/

## Figma source
Use the Figma connector to read designs. File "Glossary", file key `8cvCWqVFKlRcamFkBMgFUV`, page `423:1411`.

| Part of the site | Figma frame or component | Node ID |
|---|---|---|
| Landing (typing) | Desktop / Homepage (and Homepage2–4) | 591:11008 |
| A–Z list | Desktop / Words | 465:4382 |
| Entry (closed / hover / open) | Entry component | 488:1627 |
| Map | Map frame | 582:8874 |
| Map term pills (v2) | Word map, Property 1=Default v2 | 761:8909 |
| Map, term selected (before / after) | — | 774:11925 / 774:12082 |
| About | Desktop / About2 | 582:8548 |
| Submit | Desktop / Submit 3 | 620:2530 |
| Search | UI / Search | 554:6491 |
| Top nav | Top Nav component | (look up by name) |
| Icons | Icon variants (Awl, Goat Leather, Spine, Cord, Flypaper, Folio, Board, Endpaper, Textblock, Paper Board) | 665:3326–665:3336 |
| Mobile landing | Mobile / Homepage | 735:2628 |
| Mobile A–Z list (closed, with Filter pill) | Mobile / A–Z / Words2 | 754:3904 |
| Mobile open entry | Mobile / A–Z / Words2 / open4 | 756:5265 |
| Mobile map | Mobile / Threads | 756:8550 |
| Mobile About | Mobile / About2 | 756:5432 |
| Mobile Submit | Mobile / About1 (holds the Submit form) | 756:6387 |
| Mobile Top Nav (glass) | Mobile / UI / TopNavigation | 770:11279 |
| Mobile Filter and Search pills (glass) | Frame 297 | 756:8846 |

Mobile frames are 402×874 (the phone breakpoint is ≤600px).

When Aaron shares a Figma link or says a frame has changed: read that frame, compare it with index.html, list the differences, then make the edits. Figma uses "Lay Grotesk – Trial" in a few places; substitute Gerstner Programm FSL Medium unless told otherwise.

## How to work
- Keep index.html self-contained and working offline: no CDNs or external scripts.
- Read the current index.html before changing anything; make targeted edits, don't rewrite it.
- After a change, open the page and check it works with no console errors.
- After each finished change (checked in the browser, no console errors), commit with a short, plain message and push to main. Hold the push only if Aaron says "don't push yet".
- British English. Interface copy in German with Swiss conventions (no ß, «guillemets»).
- Pushing uses the GitHub CLI (`gh`, signed in as bobaar00, git set up with `gh auth setup-git`). Claude's permission to commit and push is in `.claude/settings.local.json`, which stays out of commits.
- GitHub Pages caches pages for up to 10 minutes. If the live site looks old after a push, wait a minute and hard-refresh (Option+Cmd+R in Safari, Cmd+Shift+R in Chrome).
- When testing in the browser, add a query like `?v=2` to the URL so it doesn't load an old cached copy.

## Design rules (from Figma)
- Font: Gerstner Programm FSL. Regular for everything except the landing word and title, which are Medium (the Submit form, Absenden button and email pill are Regular).
- Sizes: terms and large copy 68/68px; UI and descriptions 21/22px; language blocks 15px; landing term 265px with 248px line height; landing title and definition 22/22px.
- Colours: black, white, red #ff5514, grey #989898 (inactive UI), #f5f5f5 (form fields).
- Grid: 18px gutters. Everything in the right half (List column, category column, form fields, footer text) starts at page centre + 9px.
- Desktop Top Nav collapses to one row of active items on scroll and expands on hover. Active filter shows as "Material ×".

## Views
- **Landing:** term and definition type in together, orange caret; click enters the site.
- **A–Z list:** hover turns the row red; click opens the entry with icon and En/De/Fr blocks. A–Z pill slides in once you scroll, sticks 36px above the window bottom, and rests at the end of the list (Figma 665:3111); eased scrolling.
- **Map:** live force-directed term web in #f4f4f4 pills (Figma 761:8909); size by number of connections (62/41/27/18px). Five relation types, each with its own line: Generic «is a type of» (2px chevrons pointing to the broader term), Partitive «is a part of» (2.5px long dash), Associative «tool, material, step» (3px round dots), Synonym (2.5px solid), Variant «abbreviation, spelling» (2px dash-dot). The whole map follows the En/De switch. The type sets how close and how tightly linked terms sit. Hovering a term turns it and all its connections red, neighbours black; a single 92% white veil covers the rest of the web, with the lit lines and terms drawn above it; the term grows 50% and its neighbours 22% with an ease in and out (0.45s), nudging other pills aside as dragging does; the fading and colour changes ease the same way, and any variants appear as small red-outlined pills beside it. Hovering a legend item lights every connection of that type. Clicking a term (phones: tap twice) slides its entry up from the bottom on the map page, as tall as its content; the map squashes into the space above (never below 240px, 220px on phones); terms move closer together but keep their size and pill shape. The map has 18px above and below it, and 18px between the squashed map and the entry. Click the term again, the entry heading or empty map, or press Escape, to close; clicking another term swaps the entry.
- **Search:** clicking it whitens the page (96% white) and shows live results under the field, matched letters on a red background.
- **About** follows Figma "Desktop / About2"; **Submit** follows "Desktop / Submit 3".
- **Footer:** red; the page background turns red once the footer is in view, so overscroll never shows white.
- **Phones (≤600px):** 61px frosted-glass Top Nav (logo, page name, menu icon) with a menu for pages and languages. List terms left-aligned at 62px; the open entry has a category tag, definition, picture and «See synonyms and sources ↓». A–Z runs down the right edge (tap or hold and slide), and glass Filter and Search pills slide up from the bottom. The map fits one screen (tap to highlight, tap again to open). About and Submit are at 36px. The open search, open menu and open filter list have no Figma design yet; the map legend is hidden on phones.

## Browser support
Target: current and recent versions of Safari (macOS and iOS 16+), Chrome, Edge and Firefox.
- Hover styles live in one `@media (hover:hover)` block, so taps on touch screens never leave a hover colour stuck on. Add new hover rules there; keyboard `:focus-visible` states stay outside it.
- Use `svh` for screen heights, with a `vh` line before it as the fallback (iOS `vh` reaches behind the Safari toolbar).
- Prefix `-webkit-backdrop-filter` and `-webkit-hyphens` for Safari.
- Any scroll of the visitor's own (wheel, touch, scroll keys, scrollbar) cancels the eased page glide.
- Reduced motion follows the system setting live; every animation has a reduced-motion fallback.
- Check: the browser pane runs Chrome's engine; Safari's engine can parse-check the script with `osascript -l JavaScript`. Firefox isn't installed.

## Entry style (for new copy)
- Headword bold; grammar labels italic (n., f., m., pl./Pl.); plural roman.
- Origin in square brackets, cited word in italic.
- Source last, underlined, with ↗.
- All definitions and terminology are dummy copy until checked by a specialist.

## Decision log
Add new decisions below with the date.
- 2026-11-30: Synced the 20 terms in Figma "Desktop / Words" (465:4382) into ENTRIES: new definitions for 19, and Cord → Structure, Leather endband → Material, Paring → Tool, Gilt edges / Spine title / Top edge gilt → new Decoration category (filter added).
- 2026-11-30: Removed the Image view (icon grid) and its nav link, following the Figma Top Nav. Old #bilder links open the A–Z list. Icons are still shown in open entries.
- 2026-11-30: Absenden button and footer email pill changed from Medium to Regular, following Figma (Submit form 620:2632, button 620:2660, footer pill in 620:2614).
- 2026-11-30: The list opens with English headwords (En), matching the Figma A–Z frame; De is one click away.
- 2026-11-30: Map labels follow the En/De switch (English by default, matching the Figma Map frame). Search stays a live search in the GitHub version, although Figma shows it as a static illustration.
- 2026-11-30: A–Z pill changed from fixed to sticky so it stops at the end of the list instead of covering the footer; it slides in after the first scroll.
- 2026-11-30: A–Z pill is red (#ff5514) with white letters, black for the current letter and grey on hover, as in Figma 665:3111.
- 2026-11-30: Database cut to the 20 terms in Figma "Desktop / A–Z / Words"; list, map and search show only these. Landing words stay as in the Figma homepage frames. Map links rebuilt among the 20 (new links for calfskin, pigskin, folio, slipcase and leather endband are placeholders until checked by a specialist).
- 2026-11-30: A–Z pill fades out once the footer comes into view.
- 2026-11-30: Icons randomly assigned to the 20 terms as placeholders (each of the 10 icons used twice). In an open entry the synonym column is grey (#989898), as in Figma Entry / Open (488:1637); synonyms come from the map's synonym pairs (endpaper/endleaf, gilt edges/top edge gilt).
- 2026-11-30: Footer always sits at the bottom of the window on short pages (e.g. filtering by Decoration). --hdr raised from 146px to 168px because the Decoration filter adds a line to the Top Nav; About and Submit offsets adjusted so they stay where they were.
- 2026-11-30: Map lines follow Figma Group 4 (582:10615 / 582:10617): 1.25px black, synonyms solid, related terms dotted (round dots ~3px apart); legend matches. On hover the term turns red, neighbours and their lines stay black, everything else turns grey (#989898).
- 2026-11-30: Map lines updated to the revised Figma: synonyms solid 1.5px, related terms 2px round dots about 4px apart; legend matches.
- 2026-11-30: Category filters in alphabetical order after All: Decoration, Material, Structure, Technique, Tool.
- 2026-11-30: Footer email pill hover (and keyboard focus): black background with red type.
- 2026-11-30: Source citations in open entries are external links: red on hover with the ↗ arrow nudging up and right. Links are placeholders (href="#", do nothing) until real source URLs are supplied.
- 2026-11-30: Top Nav collapse is animated (about 0.4s): inactive items shrink and fade, active items glide into one row, logo shrinks; it reverses on scrolling back up. No animation for reduced-motion users.
- 2026-11-30: A–Z rows fade and rise in (0.6s) the first time they scroll into view; rows already seen stay put when the list re-renders. Top Nav items now fade and drift up 6px as the header collapses, and fade back in just after it expands. Both are off for reduced-motion users.
- 2026-11-30: Submit: a pop-up confirms a successful submission («Danke! «Begriff» ist eingereicht.», closes with Schliessen, Escape or a click outside); errors still show inline. Form fields turn grey (#989898) on hover and red while typing. Footer content drifts up 56px into place as the footer scrolls into view (off for reduced motion).
- 2026-11-30: Submit pop-up mirrors the landing intro: «Danke» types in at landing size (up to 265px, Medium, blinking red caret) with «Wir prüfen Ihren Vorschlag …» typed alongside in the landing definition style. A click anywhere or Escape untypes both, then closes. Keeps the 96% white backdrop; all copy in German.
- 2026-11-30: «Submit» in the About text links to the Submit page: underlined, red on hover and keyboard focus.
- 2026-11-30: About «Submit» underline is 4px with a 10% offset to match the type weight. Page content fades and rises in (0.6s) when switching between List, Map, About and Submit; off for reduced motion.
- 2026-12-01: A–Z pill letters (Figma 529:1135): current black; others #ff1c02, hover #df1902. Figma multiplies #ff5514 / #df4c13 over the solid #ff5514 pill, so the result is written as plain hex instead of a blend mode. Letters with no terms stay at 40% opacity.
- 2026-12-01: No gap between term rows (Figma 488:1715): rows sit 72px apart.
- 2026-12-01: Mobile landing (≤600px, Figma 735:2628): title and definition 18/21px, 27px top and bottom padding, 18px sides; term up to 111px (line height 110) broken over three hyphenated lines (mob parts in LANDING).
- 2026-12-01: Database grown to 51 terms (Aaron's list), shown in list, map and search; map links restored to the full Figma term web (582:10615). The 31 new terms have categories assigned (gilding, tooling, titling, inlay, onlay → Decoration; binding types, covering, sewing → Technique), lorem-ipsum definitions and a lorem-ipsum synonym, and random placeholder icons. Chemise uses the real Figma copy (Entry / Open 488:1628): Technique, En/De/Fr text and grey synonyms dust jacket / Schutzumschlag / jaquette, awl icon. The 20 original terms keep their Figma definitions.
- 2026-12-01: Term rows have 9px padding above and below (rows sit 90px apart); an open entry has no gap between the row and its icon and language blocks (Figma Entry / Open 488:1628).
- 2026-12-01: A–Z pill shows only letters that have terms (re-checked when filtering or searching); hover #b13d11 (Figma 529:1135).
- 2026-12-01: Landing → list: a click glides the landing up and the A–Z list (Figma «Desktop / A–Z / Words») up into view as one page; scrolling or swiping drives the same motion. The big word untypes as you go (gone by 60%). Let go before a quarter of the way and it settles back to the landing, which carries on typing. Reduced motion jumps straight to the list.
- 2026-12-01: A–Z pill padding 7px top / 6px bottom (was 4/8): the capitals sit high in their 40px line box, so this gives about 12px of red above and below the letters at the same overall height. Letters fade (0.3s colour transition) between inactive, hover and current; off for reduced motion. The Figma pill (529:1135) has no gradient or opacity fade on the letters, only the multiply blend already matched with solid colours.
- 2026-12-01: Opening a term is smoother: the entry opens in place (no list re-render), its detail eases open in height while fading and rising 24px (0.6s, like the row reveal), and the page glides to the entry with the same eased scroll as the A–Z pill. Closing eases shut (0.45s); opening another entry closes the previous one at the same time. Off for reduced motion.
- 2026-12-01: Mobile A–Z (≤600px, Figma «Mobile / A–Z / Words» 746:2835): one-row Top Nav 67px high (42px logo, A–Z / About / Submit at 20/21px 9px apart, current language on the right; tapping it switches En/De); it does not collapse on scroll. List shows terms only, centred, 62/62px, 18px apart. List/Map switch, filters and search are hidden on phones until mobile designs exist for them; open entries keep the stacked layout.
- 2026-12-02: Search veil fades instead of snapping: whitens over 0.6s (same pace as the page and row fades) and clears over 0.4s (as the A–Z pill fades out). Off for reduced motion.
- 2026-12-02: Choosing a search suggestion (Enter, arrow keys + Enter, or a click) closes search, collapses the Top Nav to its slim row and glides the list to the term at the same time, then opens it with the accordion ease; it lands just below the collapsed nav. An active category filter is cleared first so the term is in the list. A small → appears beside a suggestion on hover or keyboard selection (0.2s fade and nudge, like the source-link arrow).
- 2026-12-02: Mobile map (≤600px, 402×874 frame; no Figma mobile map yet): List / Map switch shown in the one-row Top Nav. The map is as wide as the phone and about 1.6 screens tall, scrolling with the page; type at 70% of desktop (68px terms → 48px, smallest 14px) and labels kept from overlapping. Tap a term to light it and its connections (red / black / grey, as on hover); tap it again to open the entry; tap empty space to clear. No dragging on touch, so swipes scroll. Legend still hidden on phones. Also fixed: opening a term from the map (any screen size) landed 48px high, behind the Top Nav.
- 2026-12-02: Mobile designs from Figma (402×874): **Submit** (756:6387) and **About** (756:5432) at 36/36px straight under the Top Nav; Submit fields 46px with 9px label gap and 18px between fields, Absenden a 36px black pill that hugs its text. Line breaks only at «Terminologie-datenbank» and «Änderungs-vorschlag» (soft hyphens, as in Figma). **Map** (756:8550): the whole web fits one screen below the nav (replaces the taller scrolling map); labels pushed apart sideways or vertically, terms repel less on phones. **List** (756:5265): terms left-aligned; an open entry shows the red term, a black category tag, the definition, the picture full width and «See synonyms and sources ↓», which opens the En/De/Fr blocks; other terms fade to 12%. A–Z runs down the right edge (12px Medium, current letter red): tap a letter, or hold and slide to scroll, as on iOS. Not yet done: the list frame's Top Nav (centred «A–Z» and a menu icon) needs a menu design; the open entry uses the existing icon where Figma shows a larger illustration; the A–Z keeps only letters that have terms (Figma shows all 26).
- 2026-12-02: Mobile collapsed list (Figma «Mobile / A–Z / Words1» 746:2835): terms centred, 62px rows with no gap; when an entry is open the list sets left, as in 756:5265 (open entry has 18px below it). Category filter pill (rgba(222,222,222,.96), 36px «Filter», 18px from the screen edges and bottom) slides up from below the screen once you scroll, and stays while a filter is on. Tap it and it grows upwards into the category list (All, Decoration, Material, Structure, Technique, Tool; current black, others grey); choosing one filters the list and glides to the top; the pill then shows the category with × to clear. It fades out at the footer like the A–Z. The open-pill design is not in Figma yet.
- 2026-12-02: Mobile Top Nav and list follow Figma «Mobile / A–Z / Words2» (754:3904) and «open4» (756:5265): nav is 67px with a 34px logo, the current page name centred (A–Z / Map / About / Submit, 18px) and a seven-line menu icon. List terms are left-aligned whether or not an entry is open (replaces the centred list from 746:2835). The menu icon opens a menu over the page (96% white, fades like search): A–Z, Map, About, Submit and En / De at 36px, current black, others grey; a link, a tap on empty space or Escape closes it. The open menu is not in Figma yet. The List/Map switch and single language button in the phone nav are gone (now in the menu).
- 2026-12-02: Mobile filter pill hugs its text and sits centred, 113×46px for «Filter» (Figma 754:3904, frame 756:8833), instead of spanning the screen. It widens only while the category list is open, or to fit «Material ×» when a filter is on.
- 2026-12-03: Claude now commits and pushes to main after each finished change (CLAUDE.md, permission rules in .claude/settings.local.json, GitHub CLI signed in as bobaar00). GitHub Desktop is no longer needed for pushing.
- 2026-12-03: GitHub CLI installed from the official .pkg on github.com/cli/cli/releases (unsigned, so macOS needs Privacy & Security → Open Anyway; checksum checked against GitHub's list). Project notes now list the mobile Figma frames, a phone summary under Views, and caching tips.
- 2026-12-03: Mobile A–Z slide no longer runs into the footer. Like iOS, the list bottoms out at its last term: letters near the end (e.g. T, V), which can't reach the top of the screen, stop just short of the footer, so the index stays visible under the thumb. The letter under the thumb stays red while sliding and after letting go. Scrolling on past the list still fades the index and Filter pill out at the footer.
- 2026-12-03: A–Z rows reveal as soon as any part of them is on screen (was: once 6% above the bottom edge), so on first load the list bleeds off the bottom of the window and invites a scroll instead of looking finished. Rows further down still fade and rise in one by one as you scroll.
- 2026-12-03: Mobile glass style from Figma. **Top Nav** (770:11279): 61px high (was 67), 16px side padding, 2px white edge, white highlight from the top left, 12.5px backdrop blur and 65% white, so terms blur as they pass under it. **Filter and Search pills** (756:8846): the same glass with 45% white, side by side 9px apart, centred, 36px above the bottom (was 18); Filter 117×50, Search 65×50 with the Figma magnifier. Figma's grain texture (a 271 KB image at 8% overlay) is redrawn as a tiny generated noise so index.html stays light. The Search pill opens the live search under the Top Nav at 36px (field and results), as a stand-in until there is a Figma design for it; picking a result opens the entry as on desktop.
- 2026-12-03: Filter and Search pills (756:8846) use a 4% black wash instead of 45% white, so they show clearly on a white page; edge, highlight, blur and grain unchanged.
- 2026-12-03: Filter and Search pills roll up from below the screen at full opacity (no fade in), on the same ease as the list rows and a touch quicker: 0.6s against the rows' 0.7s rise (was 0.5s, which felt too fast). A brief try at fading them in like the rows was dropped. They still fade out quickly (0.3s) at the footer and while search is open.
- 2026-12-03: Cross-browser pass. Hover colours only on devices that hover (fixes terms staying red after a tap on phones). The eased page glide stops for touch, scroll keys and the scrollbar as well as the wheel (it used to fight a finger on phones). Screen heights use svh with vh fallback (footer and search results no longer slip under the iOS toolbar). Safari prefix for hyphens; list terms hyphenate in the language shown. Reduced motion is followed live and now also covers row reveals, the faded terms, «See synonyms» arrow and form fields. See «Browser support» above.
- 2026-12-03: Map restyled and rewired. Terms sit in #f4f4f4 pills with #111 text at the Figma sizes (Word map v2, 761:8909); labels in the sketch that differ from the database (e.g. «leather binding», «chemise paper») were not copied, the database names stay. Links are now typed (generic, partitive, associative, synonym) and grew from 61 to 79; 18 new links and all type assignments are placeholders until checked by a specialist. Equivalent (the En/De pair) and Variant (spelling, abbreviation, e.g. «artists’ book», «Hldr.») appear only when a term is highlighted, so they do not crowd the web; variants are placeholders. Each type has its own line style and pull; hover turns connections red (was black); the legend is a six-item column you can hover, and is still hidden on phones. Pills are kept from overlapping at every size once the web has settled.
- 2026-12-03: Map, term selected (Figma 774:11925 → 774:12082). Clicking a term no longer jumps to the A–Z list: its entry (same layout as an open list entry) slides up from the bottom of the map page, its height set by its content, and the map squashes into the space above (min 240px desktop, 220px phones), pills easing smaller to fit. Faded terms on hover or selection now almost white out (22% opacity, pill and all; lines 20%), was solid grey. The equivalent pill is skipped when both languages share the word (Chemise).
- 2026-12-03: Map: Equivalent relation removed (the En/De switch already changes the whole map). Lines heavier and further apart in look: chevrons 2px (bigger, 14px apart), partitive 2.5px long dash, associative 3px round dots 6px apart, synonym 2.5px solid, variant 2px dash-dot; legend swatches 40px. On hover the term grows 25% and its neighbours 12%, and the layout wakes gently so they push other pills aside; the hovered term holds still under the pointer.
- 2026-12-03: Map hover eased: growth runs on a 0.45s ease-in-out curve (was a per-frame approach tied to the layout), and the fade to near-white and the red/black/grey colour changes ease over the same 0.45s. Growth increased to 50% for the term and 22% for its neighbours (was 25% / 12%). Settling sped up: a hover wakes the layout less (alpha 0.15, was 0.25) with faster cooling and more damping, so it rests in about a second instead of about four; drags also settle sooner. Bigger re-layouts (squash, resize) keep the normal pace.
- 2026-12-03: Map highlight no longer makes each faded term and line semi-transparent (lines showed through pills, which looked fussy). Instead one white veil (86%, fades in and out over 0.45s) sits over the whole web, and live copies (SVG <use>) of the lit lines and terms are drawn above it. The originals never move, so pointer, keyboard focus and dragging are unaffected; the copies follow them as they move and grow. Layers, bottom to top: lines, terms, veil, lit copies, variant pills. Pill fill is set as an attribute so the copies keep it.
- 2026-12-03: Map has 18px margin above and below (and between a squashed map and the open entry). Squashing now only moves terms: pills and type keep their size (was: shrank to as little as 60%, which also pulled the web in from the sides).
- 2026-12-03: Map no longer tangles after an entry closes (worst on phones). When an entry opens, each term's place is saved as a fraction of the map; while it is open, terms are held near those places, squashed only up and down; on closing, every term glides straight back (0.7s, ease in and out). Tested on a phone: terms return on average within 1px of where they started (was 67px, up to 224px).
- 2026-12-03: Map squash on opening an entry now matches the hover settle: terms glide to their squashed places in 0.7s (ease in and out, in step with the entry sliding up), then settle within about a second; closing glides them back the same way. Fixed the squashed web bunching low: the centring force still aimed at the middle of the full-height map.
- 2026-12-03: Illustrations: test bundle in **Assets/** (10 SVGs, 210×210, dated 261203), inlined into index.html so it still works offline, with each file's class names and ids prefixed so their styles and textures don't clash. Terms with their own drawing: endpaper, flyleaf, front board, textblock (file «Text block»), calfskin, gilt edges, goatskin, pigskin, spine, top edge gilt. The other 41 terms get one of the ten at random (fixed seed, so a term keeps the same drawing; each drawing used about equally). Replaces the earlier 10 placeholder icons, including the awl on Chemise.
- 2026-12-03: Map hover no longer feels glitchy on the squashed map. A hover now waits 70ms before it takes, so sweeping the pointer across several terms only lights the one you stop on; lit copies above the veil fade in and out (0.3s) instead of swapping, and only the copies that change fade; while an entry is open, the hovered term grows in place without shoving its neighbours about the narrow strip.
- 2026-12-03: Language blocks follow Figma 488:1637: «En», «De», «Fr» sit left-aligned at the start of their column (were right-aligned), rows 15px apart (was 22px), and each paragraph's first line indented 10px (the headword line is not).
- 2026-12-04: Squashed map: a hovered term pushes its neighbours aside again, as on the full map (it had grown in place and overlapped them); they spring back to their saved places afterwards. Hover intent on every map: 80ms before a term lights, 250ms before the highlight clears, so crossing the gap between two pills keeps the veil up instead of flashing it off and on; hovering the term already lit does nothing.
