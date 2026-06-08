# Command Canvas

A self-contained, single-file web app for building **Minecraft: Java Edition** commands — from a simple `/give` to full 21-game minigame setups with command-block recipes. No build step, no dependencies, no server. Just one HTML file.

🎮 **Live site:** `https://<your-username>.github.io/command-canvas/`
*(replace `<your-username>` once Pages is enabled — see [Deploy to GitHub Pages](#deploy-to-github-pages))*

---

## What it does

Command Canvas gives you point-and-click panels for generating correct, up-to-date Minecraft commands (targets the latest release/snapshot, using 1.21+ data components). It shows a live, syntax-highlighted preview, warns when a single command exceeds the 256-character chat limit, and copies to your clipboard in one click.

### Command categories

- **Entities** — `/summon` (with health, name, equipment, NBT) and display entities (`block_display`, `item_display`, `text_display`).
- **Items** — `/give` with enchantments, custom names, rarity, trims, and dye.
- **Players** — `gamemode`, `effect`, `xp`, `advancement` (grant/revoke *and* a custom-advancement datapack builder), `title`, `tp`, `enchant`, `clear`, `kill`.
- **World** — `time`, `weather`, `gamerule` (auto bool/int), `difficulty`, `fill`, `setblock`.
- **Logic** — `if/then` and `if/then/else` (native `/execute`), `while` loops (clock or function recursion), chat `/trigger` setups, and scoreboard "variables" with selectable criteria.
- **Minigames** — 21 ready-to-run games, each with a purpose-built arena, a top-down preview picture, and a clear multi-step command-block recipe.

### The 21 minigames

Arena/Stadium builder · Spleef · King of the Hill · Mob Arena · Deathmatch · Sumo · TNT Tag · Tag · Hide & Seek (village) · Infection · Manhunt · One in the Chamber · Death Swap · Parkour Timer · Elytra Race · Ore Rush · Fishing Derby · Battle Royale (Open) · Battle Royale (Team Arena, 2–6 teams) · Capture the Flag · Dropper

Each minigame builds its own arena and explains exactly which commands go in a repeating command block, which go in chain blocks, and which you run once in chat.

---

## Run it locally

No tooling required — it's a static page.

```bash
# clone, then just open the file
git clone https://github.com/<your-username>/command-canvas.git
cd command-canvas
open index.html        # macOS  (use "start" on Windows, "xdg-open" on Linux)
```

Or double-click `index.html` in a file browser. An internet connection is only used to load two Google Fonts (it still works offline, just with fallback fonts).

---

## Deploy to GitHub Pages

The app is served as **`index.html`** at the repository root, so the site loads at the root URL.

1. **Create the repo** on GitHub (e.g. `command-canvas`), public.
2. **Push your files** (`index.html`, `README.md`) — see [First push](#first-push).
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Choose **Branch: `main`** and **Folder: `/ (root)`**, then **Save**.
6. Wait ~1 minute. Your site goes live at:
   `https://<your-username>.github.io/command-canvas/`

Every push to `main` afterwards redeploys automatically.

---

## First push

```bash
git init
git add .
git commit -m "Initial commit: Command Canvas"
git branch -M main
git remote add origin https://github.com/<your-username>/command-canvas.git
git push -u origin main
```

---

## Versioning

For clean version history, tag releases as you go:

```bash
git tag -a v1.0.0 -m "First public version"
git push origin v1.0.0
```

Tagged versions show up under **Releases** on GitHub, and you can browse or roll back to any tag. Consider keeping a `CHANGELOG.md` noting what changed per version (new minigames, command fixes, syntax updates for new Minecraft versions, etc.).

---

## Project structure

```
command-canvas/
├── index.html      # the entire app — HTML, CSS, and JS in one file
└── README.md       # this file
```

That's it. All styling and logic are embedded in `index.html`, so there is nothing to install or compile.

---

## Tech notes

- **Vanilla everything** — no framework, no bundler. Plain HTML + CSS + JavaScript.
- **Data-driven command engine** — most commands are defined as field specs and rendered by a generic form builder; `/summon` and `/give` have bespoke panels.
- **No external runtime dependencies** — only two Google Fonts (Press Start 2P, VT323) for the Minecraft-inventory look.
- **Browser storage is not used**, so it runs anywhere a static file can be served.

---

## Contributing / feedback

Issues and pull requests welcome. Good first contributions: new minigames, support for newly added Minecraft commands or components, and arena style variants.

---

## Disclaimer

This is an unofficial fan-made tool. **Minecraft** is a trademark of Mojang Studios / Microsoft. Command Canvas is not affiliated with, endorsed by, or associated with Mojang or Microsoft. Always test generated commands on a creative world or backup before using them on anything you care about.

---

## License

Suggested: [MIT](https://choosealicense.com/licenses/mit/). Add a `LICENSE` file if you want others to reuse the code freely.
