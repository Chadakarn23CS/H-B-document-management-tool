# Project: H-1B Document Vault & Organizer

Single-file, privacy-first web app that helps someone gather, organize, track, and package the documents a U.S. H-1B petition needs (initial/cap, extension, or transfer). Pure front-end — **no backend, no build step, nothing leaves the device**. Runs by opening `index.html` in a browser, or hosted as a static site (e.g., GitHub Pages).

## Files
- `index.html` — the entire app (HTML + CSS + JS in one file). This is the product.
- `README.md` — hosting + privacy notes.
- `docs/How-to-use-the-H1B-Document-Organizer.pdf` — end-user guide (still says "extension" in places; regenerate as general H-1B — see TODO).

## External libraries (loaded from cdnjs, not vendored yet)
- JSZip 3.10.1 — read/write ZIPs
- pdf-lib 1.17.1 — merge/split PDFs, embed JPG/PNG as PDF pages
- heic2any 0.0.4 — convert iPhone HEIC/HEIF photos to JPEG before embedding

## Architecture (all in `index.html` `<script>`)
- `categories[]` — the checklist. Each: `{id,label,required,min,pattern,note}`; `pattern` is a case-insensitive regex source used to auto-detect a file's category by name.
- `loaded[]` — files currently in view `{name,path,mtime,size,file?,zipEntry?,parent?,handle?}`.
- `classify(name,path)` — maps a file to a category by (1) matching an existing vault sub-folder name in its path, (2) `overrides[filename]` (manual re-file), then (3) regex.
- **Theme**: `themePref` (auto|light|dark) in localStorage; `autoTheme()` picks light 07:00–18:59 else dark; `renderTheme()` + a 60s interval so Auto flips at day/night. `lsGet/lsSet/lsDel` are the tiny localStorage helpers.
- **Vault** (File System Access API, Chrome/Edge): `createVault` (creates a new pre-structured folder), `setVault` (open existing), `restoreVault` (reloads a remembered folder via IndexedDB `h1bvault`), `scanVault`/`scanDir`, `fileIntoVault` (writes picked files into category sub-folders), `moveInVault`.
- **Case type**: `REQ_BY_CASE` + `applyCase(type)` flips `required` flags for initial/extension/transfer.
- **Packaging**: `buildPackage` → `mergeItems` (pdf-lib merge; images embedded as pages) → `splitToLimit` (lossless split to the MB cap) → `indexHtml` cover sheet. Output saved into vault `_Packages/H1B-Package_<date>/` or downloaded as ZIP.

## Privacy model
Nothing is uploaded — all reading, sorting, and packaging is local. **AI / bring-your-own-key was intentionally removed** (v1.1); do not reintroduce network calls with document content.

## How to run / host
- Local: open `index.html`.
- Host: put `index.html` at repo root, enable GitHub Pages (HTTPS needed for vault + IndexedDB).

## TODO / next steps
1. **Vendor the 3 CDN libs** (JSZip, pdf-lib, heic2any) into `/lib` and switch `<script src>` to local paths → fully offline.
2. **Regenerate the how-to guide** as general "H-1B" (not "extension").
3. Optional: drag-to-recategorize; auto-persist custom categories (currently via Save/Load setup JSON).

## Packaging notes
- `mergeItems` converts JPG/PNG and HEIC/HEIF (via heic2any) into PDF pages; PDFs merge as-is; anything else (Word/Excel/etc.) is kept as-is AND added to `flagged[]`.
- `buildPackage` collects `flagged` into `pkgFlagged`, lists them in the `00 - INDEX.html`, and the Build handler alerts the user to add PDF versions.

## Disclaimer
Organizing aid, not legal advice. Document requirements vary by case and USCIS forms change — confirm with an immigration attorney.
