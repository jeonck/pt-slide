# Build "PT Slide" as a Mac app with one prompt

Turn this repo into a personal Mac desktop app using Claude's artifact and desktop-app features. No Claude Code, Xcode or Electron needed. You need the Claude desktop app and a plan that supports artifacts.

## How to use

1. Open Claude (desktop app) and start a new chat.
2. Paste the prompt below.
3. When Claude gives you the artifact link, open it in the Claude desktop app and click "Install as Mac app".
4. The first time you create a deck, Claude asks permission for the app to call Claude. That call uses your own account.

Status: distilled from a working build session. A fresh Claude run reproduced the app from an earlier version of this prompt in a test environment. The real install and real Claude calls were verified only in the original build.

## Prompt

```text
Build me a personal Mac desktop app from a public GitHub repo, using Claude's artifact and desktop-app features. No Claude Code and no local build tools are needed.

Source: https://github.com/jeonck/pt-slide
It has 21 deck cards (one is a 92-slide "style showcase"), made with slides-grab. Each deck is decks/<name>/slide-NN.html (720pt x 405pt), with fonts in decks/<name>/assets/fonts. In the root index.html each card has an h3 (title), a first <p> (description), a <p class="meta"> (meta), and a link to decks/<id>/viewer.html. The deck id is that folder name.

Goal: one artifact named "PT Slide" that I can install from the Claude desktop app as a Mac app (dock / Start menu), where I can browse the decks and create new ones with Claude.

Steps
1. Shallow-clone the repo in your workspace. Parse the root index.html for each deck's id, title, description and meta.
2. Package the files and publish from files, in one call or in batches of at most 25 files, one call at a time:
   - index.html (the app), decks.json (metadata)
   - data/d-<id>.json: an array of slide HTML strings per deck, with './assets/fonts/' rewritten to './fonts/'
   - fonts/*.woff2, deduplicated by filename (about 50 files)
   - lib/pptxgen.js: dist/pptxgen.bundle.js from the pptxgenjs npm package (it includes JSZip), self-hosted and loaded with a relative script tag, never from a CDN
   - Skip PDF, PPTX and preview images. Artifacts allow at most 256 files, so inline slides into per-deck JSON instead of one file per slide.
   - Some uploads may be blocked (for example a deck named "secrets"). If one is blocked, skip that deck, remove it from decks.json, and tell me. Do not retry, and do not rename files to get around the block unless I approve.
3. App features
   a. Sidebar deck list with search. Main viewer renders each slide in an iframe with srcdoc and sandbox="allow-same-origin" (so ./fonts/ resolves), at 960x540 scaled to fit. Thumbnails, arrow keys / space / Home / End, a fullscreen button, and a #<deck-id>-<slide number> hash.
   b. KO/EN UI toggle, remembered in localStorage, default from navigator.language.
   c. "New deck with Claude" using the `sample` capability. Inputs: topic, slide count (5/6/8/10), deck language, style (navy, dark, warm, mono, ocean, forest, violet, crimson, serif). Ask Claude for JSON only, with slide kinds cover / bullets / cards / stats / closing and length limits. Render with built-in templates, escape all text, never inject model-written HTML. Normalize odd output (strings where objects are expected, objects where arrays are expected).
   d. Live progress while generating: use the onText stream to show the phase, elapsed seconds, a progress bar and slide titles as they appear. Finish as soon as complete JSON is visible, even if the call never resolves. Show errors inside the dialog.
   e. Revise (send current JSON plus an instruction), delete, and persist user decks in localStorage (wrapped in try/catch).
   f. Save as HTML and as PPTX (editable text and shapes) through the `downloads` capability, shown for Claude-made decks only (repo decks are view-only). Try a Blob first, then Uint8Array, then ArrayBuffer. On failure show a toast with the stage (load / build / save) and the error code.
   g. An "Install as Mac app" button, shown only when desktop.install.state() === "available" (the `desktop` capability).
4. Publish with the title "PT Slide", then declare capabilities {desktop:{}, sample:{}, downloads:true} (a new page shows warnings until declared). When adding a capability to an existing page, declare first, then publish.
5. Test before saying it works:
   - render slides in headless Chromium for every theme
   - build a PPTX and open it with LibreOffice
   - run the create flow against a stubbed `sample`: a normal stream, one that never resolves, and one returning odd JSON shapes
   - check that a newly created deck shows its own slides, not the previous deck's (deck list entries must carry the slide spec)
6. Reply with the artifact link. Tell me to open it in the Claude desktop app and click "Install as Mac app". State clearly what you could not verify (the real install, a real Claude call).
```

## Notes

- Each person's copy is their own artifact in their own account. Calls to Claude go through the person using the app, and decks they create stay in that device's browser storage.
- The app declares only the `desktop`, `sample` and `downloads` capabilities. It has no connectors and no shared database.
- Decks are from this repo (MIT license). Check fonts' licenses under `decks/*/assets/fonts` if you redistribute them.
