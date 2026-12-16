# Sound-Maps — How to operate the code in GitHub Codespaces

This manual is for the Sound-Maps repository: [https://github.com/KalliopiKall/Sound-Maps](https://github.com/KalliopiKall/Sound-Maps)

The page is `MockupStyle1.html` — a visual mock-up of an interactive book page. Frontend-only, no backend, no frameworks, no build step. It runs in a browser, it is not published on the web.

## 1. Open the Codespace

1. Go to [https://github.com/KalliopiKall/Sound-Maps](https://github.com/KalliopiKall/Sound-Maps)
2. Click the green "Code" button, then "Codespaces"
3. Click the existing Codespace "potential happiness", or "Create codespace on main" for a new one
4. Wait for VS Code to load in the browser

If you create a NEW Codespace, it will use `.devcontainer/devcontainer.json`, which installs:

- Live Preview (`ms-vscode.live-preview`)
- Live Server (`ritwickdey.LiveServer`)

and forwards port `8000` for a static preview.

The OLD Codespace was created before that file existed, so it only has Live Server, and `python3` is not installed there. Use Live Server on port `5500` in that Codespace. To get Live Preview and `python3`, rebuild the Codespace or start a fresh one: Codespaces menu (bottom left) > Rebuild Container, or delete the old Codespace and create a new one.

## 2. Preview the page (Live Server)

1. In the Codespace file explorer, open `MockupStyle1.html`
2. Right-click `MockupStyle1.html` > "Open with Live Server", or click "Go Live" at the bottom right of VS Code
3. A browser tab opens, like: [https://potential-happiness-pj5wxvwwqr7qfrr4v-5500.app.github.dev/MockupStyle1.html](https://potential-happiness-pj5wxvwwqr7qfrr4v-5500.app.github.dev/MockupStyle1.html) The exact Codespace name / port will differ for a new Codespace.
4. Use the arrows at the bottom of the book page to move between pages 1-7. The page reloads automatically when you save a change in the HTML file.

Live Preview (new Codespaces only): Right-click `MockupStyle1.html` > "Show Preview", or use the Live Preview icon in VS Code.

Alternative preview (new Codespaces only, `python3`): In the terminal, run:

```bash
python3 -m http.server 8000
```

Then open the forwarded port `8000` in the browser.

Do NOT use port `8000` / `python3` in the old Codespace — `python3` is not installed there, so it will say "`python3`: command not found". Use Live Server instead.

## 3. How the images work

The page loads its drawings from the `Drawings/` folder, with relative paths from the repo root, for example:

- `Drawings/Handwritten-Soundmap-Abstract_1.1_06.11.26.JPG`
- `Drawings/Dewapriya-Sound-Map_1.2_05.08.26.JPG`
- `Drawings/Anbunathan-Soundmap_1.1_23.08.26.JPG`

Other images at the repo root:

| Path | What it is |
| --- | --- |
| `omnibus-logo-white.png` | the logo |
| `sand.jpg` | the sand background |

If a page shows "Image file not found at relative path: `Drawings/..`." it means that JPG file is missing from `Drawings/`, not that the path in the HTML is wrong. Check that the exact filename (including spelling, capital letters, and .JPG) is in `Drawings/`.

The 7 pages use these 6 drawings:

| Page | Drawing |
| --- | --- |
| 1 | `Handwritten-Soundmap-Abstract_1.1_06.11.26.JPG` |
| 2 | `Blank-Soundmap-Pages_06.11.26.JPG` |
| 3 | `Dewapriya-Sound-Map_1.2_05.08.26.JPG` |
| 4 | `Anbunathan-Soundmap_1.1_23.08.26.JPG` |
| 5 | `Anbunathan-Soundmap_1.2_23.08.26.JPG` |
| 6 | `Mawlawi-Soundmap_1.2_05.08.26.JPG` |
| 7 | `Blank-Soundmap-Pages_06.11.26.JPG` (same as page 2) |

Audio files, if used, live in `Sounds/`.

## 4. Add or replace an image

1. Drag the JPG file into the `Drawings/` folder in the Codespace file explorer, or upload it to `Drawings/` on github.com
2. Keep the exact filename the HTML expects, or update the filename in `MockupStyle1.html` in the bookPagesData list to match the new file
3. Save the HTML file (`Ctrl+S` on Windows)
4. Refresh the Live Server preview tab

Upload limits:

- github.com web upload: max 25 MB per file
- **Codespace / git push:** max 100 MB per file (Git warns over 50 MB)
- **Over 100 MB:** use Git LFS, or GitHub Releases

## 5. Save your changes to GitHub (commit and push)

Adding or editing files in a Codespace does NOT automatically save them to GitHub. You must commit and push, or they will be lost if the Codespace is deleted / rebuilt.

In VS Code:

1. Save open files: `Ctrl+S`
2. Click Source Control (branching icon, left side)
3. Click + to stage the changed / new files
4. Type a commit message, e.g. "Add missing Drawings JPGs"
5. Click Commit, then Sync Changes / Push

Or in the terminal:

```bash
git add Drawings/
git commit -m "Add missing Drawings JPGs"
git push
```

Check on github.com that the files are listed under [https://github.com/KalliopiKall/Sound-Maps](https://github.com/KalliopiKall/Sound-Maps)

## 6. Troubleshooting

- Preview shows "Image file not found": The JPG is missing from `Drawings/`. Upload / extract it with the exact filename from section 3. Do not rename the file in the HTML to point at a different drawing — that would show the wrong image.

- `Drawings.zip` is in the repo but no `Drawings/` folder: Unzip it in the Codespace terminal:

```bash
unzip Drawings.zip -d Drawings/
```

Then commit and push the `Drawings/` folder.

- **Live Preview is missing:** This Codespace was created before Live Preview was added to `.devcontainer/devcontainer.json`. Rebuild the Codespace or create a new one.

- "`python3`: command not found": Same reason — old Codespace, no `python3`. Use Live Server (Go Live, port `5500`) instead, or rebuild / create a new Codespace.

- Live Server stopped / preview tab says "Connecting": In the Codespace, click "Go Live" again to restart it on port `5500`, then refresh the preview tab.

- Changes do not appear on github.com: You have not committed and pushed yet. See section 5.

## Files in this repo

| Path | What it is |
| --- | --- |
| `MockupStyle1.html` | the page (only HTML file, no `index.html` yet) |
| `README.md` | what the repo is |
| `.gitignore` | files Git should ignore |
| `.devcontainer/devcontainer.json` | Codespaces setup |
| `AGENTS.md` | mock-up rules |
| `Drawings/` | drawings (JPG / PDF) |
| `Sounds/` | audio files (.wav) |
| `buttons.jpg`, `omnibus-logo-white.png`, `sand.jpg` | page assets |
| `Dewapriya-Soundmap-Contents-1.2.docx` | contents document |

]633;E;echo;0e9442f1-83d9-4907-9b71-a4c2908a85b4]633;C

## NAVIGATING THE PAGE (`MockupStyle1.html`) - DETAILED GUIDE

### Opening the page

In the Codespace, start Live Server (Go Live, port `5500`) and open `MockupStyle1.html` in the preview. If recordings do not play in a fresh Codespace, run in the terminal: `git lfs install`, then `git lfs pull`, so real audio files download instead of small LFS pointer files. If changes do not appear, hard reload the preview (`Ctrl+Shift+R`).

### Book structure and basic navigation

The book has 7 pages: cover/introduction, Contents, then the sound maps (Dewapriya p.3, Anbunathan p.4, further maps pp.5-6).

- Left/right arrows at the screen edges turn pages.
- **The page box in the lower toolbar (page: N /7):** jumps to a page: type the number and press Enter.
- Contents button (top-left) and Home return to Contents and stop/clear the audio player.
- On Contents, click a handwritten entry or page name to jump to that map; click a letter badge (B, C, H) to jump straight to that place with the spotlight on it.
- The triangle at top-right hides the upper banner (clean view). Lower banner, audio player, and left/right arrows stay visible and usable in clean view. Click it again to restore the banner.

### Places, dots, and dropdowns

- Letter badges and dashed recording dots mark places on each map.
- **Click a dot to open its dropdown:** recordings for that place (click one to play it in the audio bar) and Other maps links to the same place on other pages. Following an Other maps link lands with the spotlight centred on that place there.
- Clicking a drawing/hotspot toggles the spotlight on that place; clicking again turns it off.
- Some places may still be unwired or have no recordings yet; those honestly do nothing until recordings are added.

### The spotlight

The spotlight dims the page around one place and centres that place on screen, with a text card describing it. It switches on from Contents badges/entries, Other maps links, drawing clicks, and page arrows/jumps carry it to the same place on the next map. Only the page is dimmed; the background around the book stays its normal colour. The text card and any open dropdown move apart automatically so they never overlap and both stay clickable.

- Drag inside the lit circle to move the spotlight freely anywhere on the page, including edges and corners. A simple click still clicks dots/buttons; only dragging moves the spotlight.
- As you drag onto another drawing/dot, the text card changes to that place. Over blank paper the last card stays.
- The Drag to move button is pinned at lower-left, just above the navigation toolbar. It never moves; it is a reminder, dragging inside the circle is the main way to move the spotlight.

]633;E;echo;0e9442f1-83d9-4907-9b71-a4c2908a85b4]633;C

### Spotlight controls (Spotlight button in lower toolbar)

- **Radius slider:** size of the lit circle (default 24).
- **Zoom slider:** how much the page magnifies (default 1.55x).
- **Dim slider:** darkness outside the circle (default 55%).
- Left-right / Up-down sliders and Move buttons nudge position.
- Arrow keys nudge too; hold Shift for bigger steps.
- Centre returns to the exact place/dot. Reset position forgets the saved position for this place. Reset all restores defaults and clears every saved position.
- Positions are saved per page and place in this browser (`localStorage`), so each spotlight reopens where you left it. Radius/zoom/dim settings are also remembered.

### Audio player (lower banner)

- Play/pause and Stop buttons; progress bar you can click/drag to seek; elapsed and remaining time; volume slider (remembered).
- Choosing another recording switches tracks; choosing the same track again pauses/resumes it.
- Long titles scroll sideways while playing so the full title can be read; pausing/stopping returns the title to the start.
- Home/Contents stops playback and clears the selected track.

]633;E;echo;0e9442f1-83d9-4907-9b71-a4c2908a85b4]633;C

### Screen sizes

Layout adapts to screen shape/size: spotlight circle scales with the smaller screen dimension; on narrow screens the lower banner wraps and card/dropdown shrink and scroll instead of overflowing; on short screens panels cap their height and scroll. The Drag to move button stays just above the toolbar at every size.

### Troubleshooting

- **Recordings silent / could not load:** run `git lfs install` and `git lfs pull`, then hard reload. Large WAV files need LFS; watch LFS storage/bandwidth on the GitHub plan.

- **Spotlight in an odd place:** open Spotlight controls, press Centre or Reset all. Saved positions live in this browser only.
- **Card/dropdown in the way:** drag the spotlight; they reposition apart automatically and never cover each other.
- **Page looks stale after editing:** hard reload (`Ctrl+Shift+R`).
- **Codespace stopped:** reopen the existing Codespace; do not create a new one unless needed, and restart Live Server (Go Live).

]633;E;echo;0e9442f1-83d9-4907-9b71-a4c2908a85b4]633;C

## EXHAUSTIVE REFERENCE: EVERY BUTTON, EFFECT, CHARACTERISTIC

### 1. TOP BANNER

- **SoundMaps wordmark (top-left):** decorative title text.
- Contents button (house icon + CONTENTS, top-left): returns to the Contents page, stops and clears the audio player, and turns any spotlight off. Same as Home.
- **OMnibus of Mantrams logo (centre):** image link to the Omnibus home page. Decorative/branding plus that link.
- Nav links HOME / BROWSE / EXPLORE / MAP / ABOUT: site links to the wider Omnibus archive sections.
- **Search button (magnifier, top-right):** opens/closes the search box. Type to search pages, sites, and sounds; results appear in a dropdown under the box; clicking a result jumps to that page/place, with spotlight where the result is a place. Empty search shows a no-results note. Closing clears results.
- **Triangle button (very top-right):** clean-view toggle. Hides the upper banner and Contents button only. Lower banner, audio player, toolbar, Drag to move button, and BOTH left/right page arrows stay visible and usable. Click again to restore.
- **Banner look:** warm translucent brown/sepia bar over the sand background, dark text, Noto Sans typeface throughout the page.

]633;E;echo;0e9442f1-83d9-4907-9b71-a4c2908a85b4]633;C

### 2. PAGE ARROWS AND LOWER TOOLBAR (left to right)

- **Left arrow (screen left edge):** previous page. Right arrow: next page. Both stay in clean view. Page turn animates (about 0.9s). If a spotlight is on, arrows carry it to the same place on the next sound-map page.
- **Zoom out button (minus):** shrinks the map view.
- **Zoom percentage box:** shows current zoom; type a value + Enter.
- **Zoom in button (plus):** enlarges the map view.
- **Reset view button (circular arrow):** back to 100 percent, centred, no pan offset.
- Toggle drag pan button (move icon, starts ON): when on, drag the map background to pan around a zoomed page. When off, background drags do not pan (spotlight dragging still works inside the lit circle).
- **Spotlight button:** opens/closes the Spotlight controls popover above the toolbar. Clicking it again closes the popover.
- **Page box (page:** N /7): type a page number + Enter to jump. Jumping to a sound-map page switches the spotlight on for that page first place if none was active.
- Audio player occupies the right half of the lower banner (see section 7). Lower banner never hides.

]633;E;echo;0e9442f1-83d9-4907-9b71-a4c2908a85b4]633;C

### 3. SPOTLIGHT POPOVER (Spotlight button)

Opens above the lower toolbar; Spotlight button again closes it. Changes apply live to the active spotlight and are remembered in this browser after reload (`localStorage`).

- **Radius slider:** lit circle size, 12 to 40, default 24. Unit is vmin (percent of the smaller screen side), so the circle scales with screen shape/size.
- **Zoom slider:** page magnification under spotlight, 1.00x to 2.20x, default 1.55x. Dots/dropdowns stay constant size.
- **Dim slider:** darkness outside circle, 20 to 80 percent, default 55 percent. Dim covers the page only, never the sand background around the book.
- **Left-right slider:** spotlight offset from the place, -80 to +80 page-percent. Up-down slider: same vertically.
- **Move Left/Right/Up/Down buttons:** nudge 0.5 steps.
- **Centre button:** offset back to 0/0, exact place centred.
- **Reset position:** forget saved position for this page+place.
- **Reset all:** radius 24, zoom 1.55x, dim 55 percent, and clears every saved spotlight position.
- **Drag to move button:** pinned lower-left, just above the navigation toolbar, visible only while spotlight is on. It NEVER moves (dropdowns/cards move instead). Reminder only: drag inside the lit circle to move the spotlight. Movement over about 6px counts as drag; less is a normal click, so dots inside the circle still click. First time only, a hint pill says Drag inside the circle to move the spotlight, fading after about 4 seconds, gone after your first drag.

]633;E;echo;0e9442f1-83d9-4907-9b71-a4c2908a85b4]633;C

### 4. BOOK AND PAGES

7 pages: p.1 cover/introduction (handwritten title page), p.2 Contents, p.3 Dewapriya sound map, p.4 Anbunathan 1.1, p.5 and p.6 further sound maps, p.7 blank page. Pages are scanned handwritten drawings on paper, shown on a sand background.

- **Contents handwritten entries:** click to jump to that map with spotlight on its first place. Page-name list entries do the same. Letter badges on Contents rows (p.3/p.4 letters) jump straight to that letter place with spotlight centred on it.
- Contents text card on the empty Contents page area lists the entries; it is part of the Contents page, not a popup.
- **Page-turn effect:** pages slide/turn with a short animation; spotlight settles on the carried place after the turn.

### 5. DOTS, BADGES, HOTSPOTS, DROPDOWNS

- **Recording dots:** small dashed circles on the drawing, one per recording place, gently glowing/pulsing so they are findable even in the dimmed area. Hover shows the place name.
- **Click a dot:** dropdown opens by the dot, listing recordings (track buttons) and Other maps links. Click a track to play it; click the playing track again to pause/resume. Other maps links jump to the same place on that page, spotlight centred.
- Dropdown flips above/below the dot to stay on screen, keeps a constant readable size under spotlight zoom, scrolls inside if long, and moves/shrinks so it never overlaps the text card. Clicking elsewhere or the dot again closes it.
- **Drawing hotspots:** invisible areas over each drawing; hover highlights, click toggles spotlight + text card for that place.
- Letter badges on maps/Contents mirror the same places.
- **Honest gaps:** some buttons are unwired, some tracks are marked \[Missing\], and the Mawlawi button has no recording yet; these do nothing until files are added. Shared B/H on p.4: one dot serves both letters; H uses a tighter spotlight circle.

]633;E;echo;0e9442f1-83d9-4907-9b71-a4c2908a85b4]633;C

### 6. TEXT CARD AND SPOTLIGHT EFFECT

- **Text card:** dark card with place number/letter, name, and short description. Sits beside the circle, never covering the centred place, and never overlapping an open dropdown (it moves to the best clear spot; in tight space it shrinks/scrolls inside).
- **Card follows target:** dragging/nudging the circle onto another drawing switches the card to that place. Switching needs the new place clearly nearer (hysteresis), so it does not flicker between two places. Over blank paper the last card stays.
- **Spotlight effect:** page pans and zooms so the actual recording place/dot is exactly screen-centre; soft-edged lit circle; everything else on the page dimmed. Dragging glides smoothly (no shaking, no sticky zones) to any point including corners.
- **Saved positions:** per page+place, remembered in this browser (`localStorage` keys soundMapsSpotlight for radius/zoom/dim and soundMapsSpotlightPositions for positions; hint-seen flag too). Another browser/computer starts from exact defaults.
- **Cursor:** grab hand inside the circle, grabbing while dragging.

]633;E;echo;0e9442f1-83d9-4907-9b71-a4c2908a85b4]633;C

### 7. AUDIO PLAYER (every control, left to right)

- **Play/pause button:** plays selected track; while playing it pauses; paused it resumes. Disabled with no track selected.
- **Stop button:** stops and rewinds to 0:00; title back to start.
- Track title + status (Playing/Paused/Stopped/No track selected). Long titles scroll sideways in a loop ONLY while playing and only if too long to fit; pause/stop returns title to start. Reduced-motion system setting disables the scrolling.
- Elapsed time (left of progress bar).
- **Progress/seek bar:** click or drag to jump within the track.
- Remaining time (right, shown as -m:ss).
- **Vol label + volume slider:** loudness; remembered after reload.
- **Switching:** pick another track in a dropdown to change tracks; pick the same track to pause/resume. Home/Contents stops and clears selection. A missing file shows a could-not-load note.

### 8. KEYBOARD

- **Arrow keys:** nudge spotlight 0.5 steps while it is on; Shift+arrow nudges 2 steps. Ignored while typing in a box.
- Enter in page/zoom boxes applies the typed value.
- No other page-specific shortcuts; browser keys still work.

### 9. LOOK, FEEL, SCREEN SIZES

- Sand photograph background/desk, paper-white scanned pages, warm sepia/brown banners, dark text cards, orange dashed glowing dots, handwritten-style letter badges, Noto Sans UI.
- **Decorative only:** sand grain, banner shading, logo artwork, pencil-sketch flourishes; they do nothing when clicked.
- **Responsive:** audio/toolbar breakpoints 1400/1100/900px; at 1100px lower banner wraps and Drag to move/popover lift above it; at 700px card/dropdown cap at 88 percent of screen width and scroll; under 600px height panels cap height and scroll. Arrows, toolbar, and audio stay reachable at every size.

### 10. QUICK REFERENCE

- **Contents badge** = jump + spotlight. Dot = recordings dropdown.
- **Drawing click** = spotlight on/off. Drag in circle = move it.
- **Spotlight button** = radius/zoom/dim/position controls.
- **Triangle** = clean view (arrows stay). Arrows = turn page.
- **Home/Contents** = back to Contents, audio cleared.
- Opening, LFS, and troubleshooting: see sections above.
