![Uploading 74d871d5bab50bcd40c736756787ce0c.jpg…]()

*This project was made by kazumitsUwU in order to help other small T.O*
________________________________________
# Overlay System — Documentation

## 1. What this project is

This is the overlay system for the stream. It's made of **three separate overlays**, each shown in OBS depending on what's happening in the broadcast. Every overlay is its own self-contained HTML file with its own background image, so they can be swapped in and out as scenes.

| Overlay | File | Purpose | Status |
|---|---|---|---|
| **Overlay Game** | `Overlay Game.html` | In-match scoreboard: player names, scores, round | ✅ Ready |
| **Overlay Casters** | `caster.html` | Commentator name cards | ✅ Ready |
| **Overlay Intermission** | `OverlayInter.html` | Between-match / break screen: player names, scores, round | ✅ Ready |

## 2. How it works

All three overlays follow the same principle. Each HTML file:
- Draws its own background image full-screen.
- Reads a set of plain `.txt` files every second and displays their content in the right spot on screen.
- Automatically shrinks text that's too long so it never overflows its box.
- Automatically scales itself to fit whatever size you set the OBS source window to.

Because each overlay reads `.txt` files instead of having text typed directly into OBS, you (or a teammate, or a control-room tool) can update names/scores/round live just by editing those text files — no need to touch OBS during the show.

## 3. Components

```
overlay/
├── Overlay Game.html          → in-match scoreboard
├── caster.html                → caster name cards
├── OverlayInter.html          → intermission screen
│
├── assets/
│   └── background.png         → background art for Overlay Game
├── Caster.png                 → background art for Overlay Casters
├── interggs.png               → background art for Overlay Intermission
│
├── assets/fonts/
│   ├── Novecento-NarrowBold.woff2   → used by Overlay Game
│   ├── Novecento-NarrowBold.woff
│   ├── Novecento-NarrowBold.ttf
│   ├── Milker.woff2                 → used by Overlay Casters + Overlay Intermission
│   ├── Milker.woff
│   └── Milker.ttf
│
├── Player 1.txt                → Player 1's name (Overlay Game + Overlay Intermission)
├── Player 2.txt                → Player 2's name (Overlay Game + Overlay Intermission)
├── Score 1.txt                 → Player 1's score (Overlay Game + Overlay Intermission)
├── Score 2.txt                 → Player 2's score (Overlay Game + Overlay Intermission)
├── Round.txt                   → Round / phase label, e.g. "TOP 8" (Overlay Game + Overlay Intermission)
│
├── Caster 1 Name.txt           → Caster 1's tag + name (Overlay Casters)
└── Caster 2 Name.txt           → Caster 2's tag + name (Overlay Casters)
```

All `.txt` files must sit in the **same folder** as the HTML files (unless you edit the file paths inside each file). Because **Overlay Game** and **Overlay Intermission** read the exact same five files (`Player 1.txt`, `Player 2.txt`, `Score 1.txt`, `Score 2.txt`, `Round.txt`), you only ever update one set of files no matter which of those two scenes is live.

> Tip: a "|" in a name (e.g. `TEAM | PlayerName`) will color the part before the `|` differently from the rest — useful for team tags. See section 5 for how to change that color per overlay.

> **NB:** if a background image doesn't load (stays blank), check the path in that overlay's CSS `background-image` rule matches where you actually put the image file (some overlays expect it in `assets/`, others expect it next to the HTML file — see the table in section 5).

## 4. Setup in OBS

1. **Put everything in one folder.** Keep the HTML files, `assets/`, the background images, and all the `.txt` files together — don't rename or move them individually.
2. In OBS, go to your scene and click **+** under Sources → **Browser**.
3. Name it after the overlay (e.g. "Game Overlay", "Caster Overlay", "Intermission Overlay") and click OK.
4. In the Browser Source properties:
   - Check **Local file**.
   - Click **Browse** and select the corresponding HTML file (`Overlay Game.html`, `caster.html`, or `OverlayInter.html`).
   - Set **Width** and **Height** to whatever your canvas is (e.g. 1920 × 1080). It doesn't have to match exactly — each overlay auto-scales to fit.
   - Leave **Shutdown source when not visible** unchecked so it keeps reading the text files even when the scene isn't active.
5. Click OK. Repeat for each overlay you want as a scene/source. Switch between them in OBS depending on what's happening on stream.

### Updating names, scores, and round live

Open the relevant `.txt` file in any text editor, change the content, save. Each overlay checks its files once per second and updates automatically — no need to touch OBS.

If you're using a scoreboard/control tool (e.g. a "Simple Texts" plugin or similar) that writes to `.txt` files, just point it at these same files.

Using a scoreboard/control tool is **HIGHLY RECOMMENDED** 

## 5. Customization

| | Overlay Game | Overlay Casters | Overlay Intermission |
|---|---|---|---|
| **Font** | Novecento Narrow Bold | Milker | Milker |
| **Background path in CSS** | `assets/background.png` | `Caster.png` | `interggs.png` |
| **Boxes** | `#p2-name`, `#p2-score`, `#round`, `#p1-score`, `#p1-name` | `#caster1`, `#caster2` | `#p1-name`, `#p1-score`, `#round`, `#p2-score`, `#p2-name` |
| **Tag color (`couleurTag`)** | set in `<script>` | n/a (single solid color, no split) | set in `<script>` |

- **Font**: if text renders in a fallback font instead of the intended one, double-check the font files are in `assets/fonts/` with the exact names listed in section 3.
- **Tag color**: for Overlay Game and Overlay Intermission, edit the `couleurTag` variable near the top of the `<script>` section to change the color of the text before the `|`.
- **Box positions**: every box has its own `left` / `top` / `width` / `height` in the CSS, in % of the canvas — adjust if you ever change the background art for that overlay.
- **Background image**: replace the relevant file with a new one of the same name (or update the path in that overlay's `background-image` CSS rule).

## 6. Code main parts and language used

All three files are plain **HTML + CSS + vanilla JavaScript** — no build step, no external libraries, nothing to install. Just open one or point OBS at it.

**CSS**
- Canvas & scaling — a fixed 1920×1080 reference size that everything else is positioned against.
- Font — `@font-face` loading the overlay's custom font.
- Box styling — shared look and shared dimensions for boxes of the same type.
- Individual positions — each box's exact spot on the canvas, in %.

**JavaScript**
- Canvas scaling — resizes/repositions the overlay to fit whatever window OBS gives it, without cropping.
- Text fitting — measures each text string and shrinks its font size just enough to stay inside its box.
- Tag coloring — (Game & Intermission only) splits text on `|` and colors the part before it.
- Data config — one list (`champs`) per overlay describing which `.txt` file feeds which box.
- Data fetching — reads the `.txt` files and refreshes the display once per second.

## 7. Universality (read before reusing any of this for a new overlay)

Each of these three files was built for **its own specific background image** — its box positions, box count, colors, and file names all match that particular graphic and that particular layout. None of them is a generic plug-and-play template.

If you're building a fourth overlay or adapting one of these, treat the closest existing file as a starting point, not a fixed system — you'll need to adjust things like:
- The number of boxes and their `left` / `top` / `width` / `height` values (measured from your own background image).
- The `champs` list (which `.txt` files exist and what they feed).
- Font, colors, and any box-specific behavior (like the `|` tag coloring).

In short: copy the closest one, rename it after its role, and reshape the information inside to match whatever that overlay actually needs to show.

## 8. AI policy

Every implementation in this project was handmade. AI was used only as a measuring tool, to place text boxes precisely over each background image for more accuracy.
