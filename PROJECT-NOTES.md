# Glossar – project notes

Prototype for a bookbinding terminology website ("Terminologiedatenbank rund um Buch und Buchbinden"), built from the Figma file "Glossary" and published with GitHub Pages. Designer: Aaron (new to GitHub – explain Git steps in plain language).

## Folder
- **index.html** – the whole site in one self-contained file (HTML, CSS, JS, icons and map engine all inline). Always edit this file in place.
- **GerstnerProgrammFSLWeb-Regular.woff2** – Regular web font loaded by index.html. There is no web Medium: Medium uses the installed desktop font, otherwise Regular with a slight text-stroke.
- Git repository: github.com/bobaar00/Glossar · live at https://bobaar00.github.io/Glossar/

## How to work
- Keep index.html self-contained and working offline: no CDNs or external scripts.
- Read the current index.html before changing anything; make targeted edits, don't rewrite it.
- After a change, open the page and check it works with no console errors.
- Only commit and push when asked. Short, plain commit messages.
- British English. Interface copy in German with Swiss conventions (no ß, «guillemets»).

## Design rules (from Figma)
- Font: Gerstner Programm FSL. Regular for body, list, definitions and Submit labels; Medium for the landing word and title, the Absenden button and the email pill.
- Sizes: terms and large copy 68/68px; UI and descriptions 21/22px; language blocks 15px; landing term 265px with 248px line height; landing title and definition 22/22px.
- Colours: black, white, red #ff5514, grey #989898 (inactive UI), #f5f5f5 (form fields).
- Grid: 18px gutters. Everything in the right half (List column, category column, form fields, footer text) starts at page centre + 9px.
- Top nav collapses to one row of active items on scroll and expands on hover. Active filter shows as "Material ×".

## Views
- **Landing:** term and definition type in together, orange caret; click enters the site.
- **A–Z list:** hover turns the row red; click opens the entry with icon and En/De/Fr blocks. Floating A–Z pill with eased scrolling.
- **Map:** live force-directed term web; text size by number of connections (68/45/30/20px); hover highlights neighbours; click opens the entry.
- **Image:** icon grid; click opens the entry.
- **Search:** clicking it whitens the page (96% white) and shows live results under the field, matched letters on a red background.
- **About** follows Figma "Desktop / About2"; **Submit** follows "Desktop / Submit 3".
- **Footer:** red; the page background turns red once the footer is in view, so overscroll never shows white.

## Entry style (for new copy)
- Headword bold; grammar labels italic (n., f., m., pl./Pl.); plural roman.
- Origin in square brackets, cited word in italic.
- Source last, underlined, with ↗.
- All definitions and terminology are dummy copy until checked by a specialist.

## Decision log
Add new decisions below with the date.
- 2026-11-30: Footer bounce colour. Safari takes the overscroll colour from the body background, so body has none; the white sits on #site and html turns red when the footer is in view.
