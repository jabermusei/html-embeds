# HTML Embeds for Presentations

This repository hosts small, self-contained HTML snippets you can embed in presentations that support web embeds (e.g., via an `<iframe>` or a platform "Embed" feature).

## How to publish with GitHub Pages
1. Create a new GitHub repo and upload these files.
2. On GitHub, go to **Settings › Pages**, set **Source** to **Deploy from a branch**, choose the default branch and **/ (root)**.
3. Your site will be served at `https://<username>.github.io/<reponame>/`.
4. Each embed lives in `/embeds/<name>.html`, so the full URL is `https://<username>.github.io/<reponame>/embeds/<name>.html`.

## How to create a new embed
- Duplicate one of the files in `/embeds/` and edit the HTML.
- Keep each embed **self‑contained** (load assets from `/assets` or a trusted CDN).
- Prefer semantic HTML; keep width responsive; avoid fixed heights.
- Test by opening the file directly in a browser, then via the Pages URL.
