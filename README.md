# Overlay Game — Documentation

## 1. What this project is

This is the **Overlay Game** — the scoreboard shown live during matches (player names, scores, and round/phase label). It's part of a larger overlay system for the stream, which will eventually include several overlays for different moments of the broadcast. Each overlay is named after its role, so you can tell at a glance what it's for:

| Overlay | Purpose | Status |
|---|---|---|
| **Overlay Game** (this one) | In-match scoreboard: player names, scores, round | ✅ Ready |
| **Overlay Casters** | Commentator name cards | 🔜 Planned |
| **Overlay Intermission** | Between-match / break screen | 🔜 Planned |

Each overlay is its own self-contained HTML file with its own background image, so they can be swapped in and out in OBS depending on what's happening on stream.

## 2. How it works

The overlay is a single HTML file (`Overlay Game.html`) that:
- Draws your background image (`assets/background.png`) full-screen.
- Reads 5 plain `.txt` files every second (Player names, Scores, Round) and displays their content in the right spot on screen.
- Automatically shrinks text that's too long so it never overflows its box.
- Automatically scales itself to fit the OBS source window, whatever size you set it to.

Because it reads `.txt` files instead of having text typed directly into OBS, you (or a teammate, or a control-room tool) can update names/scores live just by editing those text files — no need to touch OBS during the show.

## 3. Components

```
overlay/
├── Overlay Game.html        → the overlay itself (structure, style, logic)
├── assets/
│   ├── background.png      → the graphic background (boxes, logos, borders)
│   └── fonts/
│       ├── Novecento-NarrowBold.woff2
│       ├── Novecento-NarrowBold.woff
│       └── Novecento-NarrowBold.ttf
├── Player 1.txt             → Player 1's name
├── Player 2.txt             → Player 2's name
├── Score 1.txt               → Player 1's score
├── Score 2.txt               → Player 2's score
└── Round.txt                → Round / phase label (e.g. "TOP 8")
```

All five `.txt` files must sit in the **same folder** as `Overlay Game.html` (unless you edit the file paths inside the file).

> Tip: a "|" in a name (e.g. `TEAM | PlayerName`) will color the part before the `|` in green — useful for team tags.

> **NB:** if the assets don't load (background stays blank), take the background image out of the `assets` folder and place it next to `Overlay Game.html` directly, then remove `assets/` from the image path in the code (in the `.overlay` CSS rule, `background-image: url("assets/background.png")` → `url("background.png")`).

## 4. Setup in OBS

1. **Put everything in one folder.** Keep `Overlay Game.html`, `assets/`, and the five `.txt` files together — don't rename or move them individually.
2. In OBS, go to your scene and click **+** under Sources → **Browser**.
3. Name it (e.g. "Game Overlay") and click OK.
4. In the Browser Source properties:
   - Check **Local file**.
   - Click **Browse** and select `Overlay Game.html` from the overlay folder.
   - Set **Width** and **Height** to whatever your canvas is (e.g. 1920 × 1080). It doesn't have to match exactly — the overlay auto-scales to fit.
   - Leave **Shutdown source when not visible** unchecked so it keeps reading the text files even when the scene isn't active.
5. Click OK. The overlay should appear on your scene.

### Updating names, scores, and round live

Open the relevant `.txt` file in any text editor, change the content, save. The overlay checks the files once per second and updates automatically — no need to touch OBS.

If you're using a scoreboard/control tool (e.g. a "Simple Texts" plugin or similar) that writes to `.txt` files, just point it at these same five files.

## 5. Customization

- **Font**: the overlay uses "Novecento Narrow Bold". If it's not loading, double-check the font files are in `assets/fonts/` with the exact names listed above.
- **Tag color** (text before `|`): edit the `couleurTag` variable near the top of the `<script>` section.
- **Box positions**: each box (`#p2-name`, `#p2-score`, `#round`, `#p1-score`, `#p1-name`) has its own `left`/`top`/`width`/`height` in the CSS, in % of the canvas — adjust if you change the background art.
- **Background image**: replace `assets/background.png` with a new file of the same name (or update the path in the CSS `background-image` rule).

## 6. Code main parts and language used

The file is plain **HTML + CSS + vanilla JavaScript** — no build step, no external libraries, nothing to install. Just open it or point OBS at it.

**CSS**
- Canvas & scaling — a fixed 1920×1080 reference size that everything else is positioned against.
- Font — `@font-face` loading Novecento Narrow Bold.
- Box styling — shared look (`.box`) and shared dimensions (`.name`, `.score`) for the text boxes.
- Individual positions — each box's exact spot on the canvas, in %.

**JavaScript**
- Canvas scaling — resizes/repositions the overlay to fit whatever window OBS gives it, without cropping.
- Text fitting — measures each text string and shrinks its font size just enough to stay inside its box.
- Tag coloring — splits text on `|` and colors the part before it.
- Data config — one list (`champs`) describing which `.txt` file feeds which box.
- Data fetching — reads the `.txt` files and refreshes the display once per second.

## 7. Universality (read before reusing this for a different overlay)

This code was built for **this specific overlay** — its box positions, box count, colors, and file names all match this particular background image and this particular scoreboard layout. It is **not a generic plug-and-play template**.

If you're building a different overlay (Casters, Intermission, etc.) or adapting this one, treat this file as a starting point, not a fixed system — you'll need to adjust things like:
- The number of boxes and their `left`/`top`/`width`/`height` values (measured from your own background image).
- The `champs` list (which `.txt` files exist and what they feed).
- Font, colors, and any box-specific behavior (like the `|` tag coloring).

In short: copy it, rename it after its role, and reshape the information inside to match whatever that overlay actually needs to show.