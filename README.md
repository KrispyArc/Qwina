# QWINA — GitHub Pages website

A responsive, anime-inspired futuristic showcase and developer-documentation site for the QWINA local-first AI desktop-assistant project.

## Files

- `index.html` — page content and sections
- `styles.css` — responsive theme and layouts
- `script.js` — mobile navigation
- `assets/qwina-mark.svg` — favicon

## Preview locally

Open `index.html` in a browser. For a local development server, run this from the project folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a **public** GitHub repository named `Qwina-Website`.
2. Upload all files and folders in this project. Keep `index.html` at the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then save.
6. Wait for the Pages deployment and open the URL shown in Settings → Pages.

The expected URL format is:

`https://YOUR-USERNAME.github.io/Qwina-Website/`

## Customize before publishing

Search `index.html` for:
- `YOUR-USERNAME` is only in this README; replace it in the example if desired.
- Add your GitHub repository URL to the header or footer if you want a direct source-code link.
- Replace the gallery placeholders with your own screenshots. Put image files in `assets/` and update the gallery markup, for example:
  `<img src="assets/qwina-demo.png" alt="QWINA desktop demo">`
- Add real demo clips only after checking that screenshots do not expose personal information, private chats, file paths, tokens or account details.
- Add a contact link or social profile if you want visitors to reach you.

## Accuracy notes

The site intentionally avoids a fabricated overall completion percentage or unmeasured competitor score.

- Current project code includes the listed core prototype capabilities.
- The Phase 1 report says the five code changes were implemented and compiled; testing on the target PC is still pending.
- “Hey Qwina”, unified request handling, stronger action validation, additional reliability work, memory and remote access are roadmap items, not claims of completed features.
- Update the status section after you run the real regression tests.

## Important security notes

- Do **not** publish API keys, `.env` files, passwords, private logs, personal file paths, private screenshots or sensitive account data.
- Keep the actual assistant source repository private unless you have reviewed it for secrets and are ready to open-source it.
- GitHub Pages is static hosting. It publishes this website; it does not host or run the local Python assistant.
- This site uses Google Fonts from Google Fonts. If you want a fully offline/no-third-party version, remove the font preconnect and stylesheet lines from `index.html`; system fallbacks will be used.
