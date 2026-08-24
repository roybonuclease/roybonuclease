# roybonuclease.github.io

Personal academic site for Arkaprava Roychaudhury, Ph.D. ‚Äî migrated from Google Sites.

Plain HTML/CSS/JS. No build step, no dependencies to install.

## Files
- `index.html` ‚Äî all page content (About, Education, Publications, Protocols, Contact)
- `style.css` ‚Äî styling
- `script.js` ‚Äî tiny bit of interactivity (footer year, active nav link)

## Deploy on GitHub Pages (free, ~5 minutes)

1. **Create the repo.** On GitHub, click **New repository**.
   - If you want it at `https://roybonuclease.github.io`, name the repo exactly `roybonuclease.github.io` (must match your username).
   - Otherwise any name works, e.g. `personal-site` ‚Äî it'll be served at `https://roybonuclease.github.io/personal-site`.
   - Keep it Public.

2. **Upload these three files** (`index.html`, `style.css`, `script.js`) to the repo root.
   - Easiest: on the repo page, click **Add file ‚Üí Upload files**, drag all three in, commit.
   - Or via git:
     ```bash
     git clone https://github.com/roybonuclease/roybonuclease.github.io.git
     cd roybonuclease.github.io
     # copy index.html, style.css, script.js in here
     git add .
     git commit -m "Migrate site from Google Sites"
     git push
     ```

3. **Turn on Pages.**
   - Repo ‚Üí **Settings ‚Üí Pages**.
   - Under "Build and deployment", set Source to **Deploy from a branch**.
   - Branch: `main`, folder: `/ (root)`. Save.

4. **Visit your site** a minute or two later:
   - `https://roybonuclease.github.io` (if you used the special repo name), or
   - `https://roybonuclease.github.io/<repo-name>` otherwise.

## What changed vs. the Google Sites version
- Everything from Home, Education, Publications, and Contact is carried over faithfully.
- The Protocols page currently lists all five protocol titles with a short description each; only the CRISPR protocol had its full step-by-step text available to migrate, so the rest are marked as "coming soon" ‚Äî send me the content from the other four pages and I'll drop the full text in.
- The "Pretty pictures and nice videos" page wasn't ported (Google Sites doesn't expose that content in a fetchable form) ‚Äî happy to add a gallery if you send the images.
- Social links (GitHub, LinkedIn, Bluesky, X) are carried over in Contact.

## Editing later
Everything is in plain HTML ‚Äî open `index.html` in any text editor and edit the text directly. No CMS, no rebuild required.
<img width="468" height="642" alt="image" src="https://github.com/user-attachments/assets/72599e01-3086-4b27-85a8-439a761acbf4" />

