]633;E;echo '# Sound-Maps';0e9442f1-83d9-4907-9b71-a4c2908a85b4]633;C# Sound-Maps

Interactive sound maps of the Kataragama temple complex, presented
as a handwritten book you can page through in the browser. Each
map is a scanned drawing; places on the drawing are marked with
letter badges and recording dots, and clicking them plays field
recordings from that place.

The whole experience is one self-contained page:
**MockupStyle1.html** - frontend only, no backend, no frameworks,
no build step. It runs in a standard browser.

## The book

7 pages, turned with the left/right edge arrows:

| Page | Contents |
|---|---|
| 1 | Cover / introduction (handwritten title page) |
| 2 | Contents, with clickable entries and letter badges |
| 3 | Dewapriya sound map |
| 4 | Anbunathan sound map 1.1 |
| 5-6 | Further sound maps |
| 7 | Blank page |

Pages are scanned handwritten drawings on paper, shown on a sand
background with warm sepia banners.
]633;E;echo;0e9442f1-83d9-4907-9b71-a4c2908a85b4]633;C
## Features

- **Contents navigation** - handwritten entries, page names, and
  letter badges (B, C, H...) jump to a map or straight to a place.
- **Recording dots and dropdowns** - glowing dashed dots open a
  dropdown of recordings for that place plus Other maps links to
  the same place on other pages.
- **Adjustable draggable spotlight** - dims the page around one
  place, centred exactly on it. Drag inside the lit circle to move
  it freely, including edges/corners; the text card follows the
  nearest drawing and never overlaps an open dropdown. Radius,
  zoom, dim, and position are adjustable (Spotlight button),
  positions are saved per page and place, and the dim covers the
  page only, never the background. The Drag to move button is
  pinned lower-left above the toolbar and never moves.
- **Clean view** - the triangle top-right hides the upper banner;
  page arrows, lower banner, and audio player stay usable.
- **Audio player** - play/pause, stop, seek bar, elapsed/remaining
  time, remembered volume, track switching, and long titles that
  scroll while playing so the full title can be read.
- **Search** - magnifier top-right searches pages, sites, sounds.
- **Zoom and pan** - toolbar zoom in/out, percentage box, reset
  view, and drag-pan toggle for exploring a zoomed page.
- **Responsive** - layout adapts to screen shape/size; banner wraps
  on narrow screens, card/dropdown shrink and scroll, spotlight
  circle scales with the smaller screen dimension.
- **Remembered settings** - spotlight radius/zoom/dim, per-place
  positions, and volume persist in the browser (localStorage).
]633;E;echo;0e9442f1-83d9-4907-9b71-a4c2908a85b4]633;C
## How to open / run

1. Open the existing GitHub Codespace for this repository.
2. Start Live Server (Go Live) - it serves on port 5500.
3. Open **MockupStyle1.html** in the preview.
4. If recordings do not play (fresh Codespace), run in the
   terminal: git lfs install, then git lfs pull. The audio is
   stored in Git LFS; without this step only small pointer
   files are present and tracks will not load.
5. If edits do not appear, hard reload the preview
   (Ctrl+Shift+R). No publishing or build step is needed.

## Repository structure

| Path | What it is |
|---|---|
| MockupStyle1.html | The whole interactive page (HTML/CSS/JS) |
| MANUAL.txt | Detailed manual: every button, effect, control |
| Sounds/ | Field recordings (WAV, Git LFS) |
| Anbunadhan-Soundmap-1/ , Anbunadhan-Soundmap-2/ | Map assets |
| Drawings/ , Drawings.zip | Scanned handwritten drawings |
| sand.jpg , buttons.jpg , omnibus-logo-white.png | Page artwork |
| Dewapriya-Soundmap-Contents-1.2.docx | Contents document |
| .devcontainer/ | Codespaces configuration |
| .gitattributes / .gitignore | LFS tracking and ignore rules |
| AGENTS.md | Mock-up design rules for contributors |
]633;E;echo;0e9442f1-83d9-4907-9b71-a4c2908a85b4]633;C
## Audio and data notes

- 46 WAV recordings, about 3.9 GB, stored with Git LFS.
- 38 tracks are wired to buttons and playable.
- Honest gaps: about 15 buttons are still unwired, marked
  [Missing], or waiting for a file (including Mawlawi). They
  do nothing until recordings are added and wired.
- LFS storage/bandwidth counts against the GitHub plan
  allowance; keep an eye on billing if clones/pulls grow.

## Navigating (summary)

Contents badge = jump + spotlight. Dot = recordings dropdown.
Drawing click = spotlight on/off. Drag inside the lit circle =
move the spotlight. Spotlight button = radius/zoom/dim/position
controls. Triangle top-right = clean view (arrows stay).
Edge arrows = turn page. Home/Contents = back to Contents,
audio cleared. Arrow keys nudge the spotlight (Shift = bigger).

For every single button, effect, and characteristic, see
**[MANUAL.txt](MANUAL.txt)** - the exhaustive reference.

## Browser and screen sizes

Works in a standard modern browser. Layout adapts from wide
desktop to narrow laptop and short screens: the lower banner
wraps, text card and dropdown shrink/scroll instead of
overflowing, and controls stay reachable. Reduced-motion
system settings disable the scrolling track title.

## Troubleshooting

- **Recordings silent / could not load** - git lfs install,
  then git lfs pull, then hard reload.
- **Spotlight in an odd place** - Spotlight button, then Centre
  or Reset all. Saved positions live in this browser only.
- **Page looks stale after editing** - hard reload
  (Ctrl+Shift+R).
- **Codespace stopped** - reopen the existing Codespace and
  restart Live Server (Go Live).

## Status

Working visual mock-up. Known limitations are the unwired
buttons above and the fresh-Codespace LFS step; both are
documented in MANUAL.txt.
