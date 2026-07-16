# H-1B Document Vault & Organizer

A single-file, privacy-first web app that helps people gather, organize, track, and package the documents a U.S. H‑1B petition needs (initial/cap, extension, or transfer). Pure front-end — no backend, no build step, **nothing ever leaves the device**.

**Live app:** `https://chadakarn23cs.github.io/H-B-document-management-tool/` (fill in after you deploy — see below)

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

## Deploy to GitHub Pages (about 5 minutes)

This repo is already static and Pages-ready (`index.html` at the root, `.nojekyll` included).

### Option A — GitHub website (no command line)
1. Create a new repository on github.com (e.g. `h1b-doc-organizer`), **Public**.
2. Click **Add file → Upload files**, drag in everything from this folder (`index.html`, `README.md`, `LICENSE`, `.nojekyll`, `docs/`), and **Commit**.
3. Go to **Settings → Pages**. Under **Build and deployment → Source**, choose **Deploy from a branch**, pick your branch (`main`) and folder **/ (root)**, then **Save**.
4. Wait ~1 minute, then your app is live at `https://chadakarn23cs.github.io/H-B-document-management-tool/`.

### Option B — command line (from this folder)
```bash
cd ~/Desktop/Visa/h1b-doc-organizer      # this folder
git init
git add -A
git commit -m "H-1B Document Vault & Organizer"
git branch -M main
git remote add origin https://github.com/Chadakarn23CS/H-B-document-management-tool.git
git push -u origin main
```
Then enable Pages as in step 3 above. (If you have the GitHub CLI: `gh repo create <repo-name> --public --source=. --push` does the create + push in one line.)

> HTTPS (which GitHub Pages provides) is required for the vault's File System Access API and IndexedDB, so the "remember my folder" feature works on the live site.

## How people use it

- **Online:** just open the live GitHub Pages link in Chrome or Edge — no install, no sign-up.
- **Offline / download:** on the repo page click **Code → Download ZIP** (or download `index.html` directly), then double-click `index.html`. Most features work from a local file; the "remember my folder" vault works best on the hosted HTTPS link.

## Third-party libraries (loaded from cdnjs)

- [JSZip](https://stuk.github.io/jszip/) — read/write ZIPs
- [pdf-lib](https://pdf-lib.js.org/) — merge/split PDFs and embed images
- [heic2any](https://github.com/alexcorvi/heic2any) — convert iPhone HEIC photos to JPEG

The app needs an internet connection the first time it loads (to fetch these from the CDN). To make it fully offline, download those three files into a `/lib` folder and change the `<script src>` tags in `index.html` to local paths.

## License

MIT — see [LICENSE](LICENSE). Personal organizing aid, **not legal advice**; document requirements vary by case and USCIS forms change over time, so users should always confirm the exact list with their immigration attorney.
