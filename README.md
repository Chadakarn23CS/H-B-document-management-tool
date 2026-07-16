# H-1B Document Vault & Organizer

A single-file, privacy-first web app that helps people gather, organize, track, and package the documents a U.S. H‑1B petition needs (initial/cap, extension, or transfer). Pure front-end — no backend, no build step, **nothing ever leaves the device**.

## Use it — no install, no sign-up

**Anyone (no GitHub or git needed):** just open the link in Chrome or Edge →
### 👉 https://chadakarn23cs.github.io/H-B-document-management-tool/

**Prefer to keep it fully offline?** On the repo page click **Code → Download ZIP** (or download `index.html`), then double-click `index.html`. Everything works locally; the "remember my folder" vault works best on the link above.

## What it does

- **Vault** (Chrome/Edge): create or open one folder on the user's own computer as a permanent store. The app remembers it (IndexedDB) and re-reads it every time it opens.
- **Add files from anywhere** → auto-sorted into the right category sub-folder by file name; unrecognized files go to `_Unsorted`.
- **Case type** selector (initial / extension / transfer) adjusts which documents are required.
- **Freshness tracking**: shows when each document was last updated and what's still missing.
- **Build package**: merges each category into one PDF (JPG, PNG, and **iPhone HEIC** photos convert to PDF pages automatically), splits losslessly to a size cap, adds a timestamped index; anything that can't be merged (Word/Excel/etc.) is flagged. Saved into the vault's `_Packages/` or downloaded as a ZIP.
- **Auto day/night theme** (🌓 → ☀️ → 🌙), remembered per device.

## Privacy

Nothing is uploaded, ever. All file reading, sorting, and packaging happen locally in the browser. There is no server, no account, no tracking, and no AI/API calls.

---

## Host your own copy (optional — for developers)

**Most people don't need this — just use the link at the top.** This section is only if you want to fork and run your own version. The repo is static and GitHub Pages–ready (`index.html` at the root, `.nojekyll` included): push it to your own repo, then **Settings → Pages → Deploy from a branch → `main` / `(root)`**. HTTPS (which Pages provides) is required for the vault's File System Access API and IndexedDB, so the "remember my folder" feature works on the live site.

## Third-party libraries (loaded from cdnjs)

- [JSZip](https://stuk.github.io/jszip/) — read/write ZIPs
- [pdf-lib](https://pdf-lib.js.org/) — merge/split PDFs and embed images
- [heic2any](https://github.com/alexcorvi/heic2any) — convert iPhone HEIC photos to JPEG

The app needs an internet connection the first time it loads (to fetch these from the CDN). To make it fully offline, download those three files into a `/lib` folder and change the `<script src>` tags in `index.html` to local paths.

## License

MIT — see [LICENSE](LICENSE). Personal organizing aid, **not legal advice**; document requirements vary by case and USCIS forms change over time, so users should always confirm the exact list with their immigration attorney.
