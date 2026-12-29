# Abhinandan's Storyboard Builder

**A free, open-source, browser-based storyboarding tool for filmmakers.**

Drag in your frames, sketch annotations or draw from scratch, add shot details and dialogue, present timed animatics, and export print-ready PDFs or on-set shot lists — no sign-ups, no subscriptions, works offline.

**Live app:** https://abhi-photospace.github.io/Storyboard-Builder/  
**Current version:** 2.6.5 (testing build)

---

## Features

- **Project setup & WYSIWYG pages:** Choose paper size (A4, A3, A5, Letter, Legal, Tabloid), portrait/landscape, layout (`2`, `3`, `4` rows or panel grids), and aspect ratio (`16:9`, `2.39:1 Scope`, `1.85:1 Flat`, `IMAX 1.43:1`, `Academy`, `9:16 vertical`, or custom).
- **Rich shot details:**
  - Core fields: Shot size (`EST`–`ECU`, `Cowboy`, `OTS`, `POV`, `INS`, custom), **Lens** (with quick-pick focal lengths), and **Notes**.
  - Optional fields: **Angle**, **Movement**, **Camera notes**, **Lighting**, **Sound**, **Cast**, **Dialogue**, **Duration**, and unlimited **Custom fields**.
  - **Default fields per project:** Pick which optional fields automatically appear on new shots (in **Page setup**), with one-click **Apply to all**.
- **Images & framing:** Drag-and-drop multiple images (auto-fills empty frames), **Fit / Fill** toggle with pan/zoom/rotate focal-point cropping, and **horizontal flip (`⇄`)**.
- **Vector sketch & annotation editor:**
  - Tools: Select, Pen, Line, Arrow (bendable quadratic curves), Rectangle, Ellipse, Triangle, Fill bucket, Eyedropper, Eraser, and **Text labels (`N`)**.
  - **Onion skin:** Faintly overlay the previous shot while sketching for match cuts and continuity.
  - Rule-of-thirds overlay, color wheel + HEX + recent colors, undo/redo, resize/rotate handles, and proportional sketch rescaling if you change aspect ratio.
- **Scenes panel & Presentation mode:** Sidebar with scene summaries, running-time rollups, and thumbnails. Fullscreen **Present** mode steps through shots automatically using each shot's `Duration` (3 s fallback).
- **Autosave & portable backups:**
  - Your project and images **autosave locally in IndexedDB** (no 5 MB `localStorage` limit), with a live status dot in the toolbar.
  - Save/open portable **`.storyboard.zip`** project files (images + JSON; legacy `.json` files still open).
  - Clicking **File › New project** prompts to save your current project first (skipped when the project is empty/new).
- **Exports:**
  - **Storyboard PDF** with pre-export checks (missing shot sizes, overflowing notes, empty frames) and clear omitted blank-page count. Supports Indic scripts (Kannada, Hindi, Tamil, etc.) via browser text shaping.
  - **On-set Shot List PDF** with optional **`Done` (`☐`) checklist column**, automatic hiding of empty optional columns, and compact thumbnail sizing for vertical (`9:16`) projects.
  - **Shot List CSV** (Excel, Google Sheets, Numbers) including `Done` and `Dialogue` columns with formula-injection protection.
- **Offline PWA:** Works offline and can be installed from the browser or downloaded as a single standalone HTML file via **File › Download app**.

---

## Keyboard Shortcuts

### Workspace
| Shortcut | Action |
|---|---|
| `Ctrl + N` / `Alt + N` | New project (prompts to save if non-empty) |
| `Ctrl + S` | Save project (`.storyboard.zip`) |
| `Ctrl + O` | Open project (`.storyboard.zip` or `.json`) |
| `Ctrl + Z` / `Ctrl + Y` | Undo / Redo (outside text fields) |
| `Ctrl + Mouse wheel` | Zoom pages |
| `Shift + Drop` shot | Swap two shots instead of inserting |
| `Esc` | Close open menu or Scenes panel |

### Sketch Editor
| Key | Tool / Action |
|---|---|
| `V` | Select (move, resize, rotate, bend) |
| `P` | Pen |
| `L` | Line |
| `A` | Arrow |
| `R` | Rectangle (`Shift` for square) |
| `O` | Ellipse (`Shift` for circle) |
| `T` | Triangle (`Shift` for equilateral) |
| `B` | Fill bucket |
| `I` | Eyedropper |
| `E` | Eraser |
| `N` | Text label |
| `Ctrl + A` | Select all |
| `Ctrl + Z` / `Ctrl + Y` | Undo / Redo inside sketch |
| `Delete` / `Backspace` | Delete selection |

### Presentation Mode
| Key | Action |
|---|---|
| `Space` | Play / Pause |
| `←` / `→` (or `PageUp` / `PageDown`) | Previous / Next shot |
| `Home` / `End` | First / Last shot |
| `Esc` | Exit presentation |

*(On macOS, use `Cmd` in place of `Ctrl`.)*

---

## Releasing a New Version

Version numbers stay in sync automatically via [`.github/workflows/version.yml`](.github/workflows/version.yml). To cut a new version:

- Publish a **GitHub Release** (e.g. `v2.7.3`), **or**
- Push a git tag: `git tag v2.7.3 && git push --tags`, **or**
- Run **Actions › Sync version on release / tag › Run workflow** manually.

The workflow updates `APP_VER` in `index.html`, the cache key in `sw.js`, and the version line in `README.md`, then commits back to `main`.

---

## About the Developer

Built by **Abhi (Abhinandan R Bharadwaj)**, a film student at Srishti Manipal Institute of Art, Design and Technology in Bengaluru.

- **Email:** abhi.fotospace@gmail.com
- **Instagram:** [@abhi.photospace](https://www.instagram.com/abhi.photospace/)
- **YouTube:** [@abhi.photospace](https://www.youtube.com/@abhi.photospace)
