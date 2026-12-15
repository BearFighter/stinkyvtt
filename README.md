# StinkyVTT

Character-sheet bridge + basic VTT board for the GM Desk hub (Soulbound · Dark Heresy · Delta Green).

- `sheets/` — character sheet bridge: DM-gated creation stages (GM approves each stage; players fill only the open stage), or per-sheet **free-fill creation** toggled by the GM so players can fill every field while the GM reads the steps aloud (stages stay as a checklist). Live sync to the hub when reachable; otherwise browser-local with JSON export/import.
- `vtt/` — theatre-of-the-mind table board: scene, sheet/turn-order tokens over GM-provided or generated maps, clocks, quick log, open loops (GM view only).

## How it connects

- **Served from the GM's hub** (`http://127.0.0.1:3000/sheets/`, `/vtt/`): fully live — sheets, party dials, run state, and map assets sync through the hub API.
- **Hosted on GitHub Pages (https):** browsers can't call `http://127.0.0.1:3000` from an https page, so the pages fall back to browser-local storage. Use **Export/Import JSON** on the sheets page to move characters, and treat the Pages copy as the player-facing shell. **All source/game material stays on the GM's PC** — assets are stored and served by the hub, never uploaded here; this repo contains only the two static pages.

## Deploy (GitHub Pages)

This folder is a plain static site (no build step):

1. Push to a GitHub repo (`main` branch, root).
2. Repo **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/ (root)`**.
3. Site goes live at `https://<owner>.github.io/<repo>/`.

## Keeping this copy in sync with the hub

`sheets/` and `vtt/` here are copies of `qwen-hub/public/sheets/` and `qwen-hub/public/vtt/`. After changing them in the hub, re-copy both folders, commit, and push.
