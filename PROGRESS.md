# Implementation progress — H-1B Organizer improvements

Loop execution of the approved plan. Each phase: edit `index.html` → verify → log outcome below.
Legend: ✅ done & verified · ⚠️ done with a caveat · ⏳ in progress · ⬜ not started

| Phase | What | Status |
|------|------|--------|
| 1  | Smarter filename classification | ✅ |
| 1b | Local on-device content fallback | ✅ |
| 2  | Per-file "move to category" control | ✅ |
| 3  | Duplicate "already exists" warning | ✅ |
| 4  | Browsable package output (save loose files) | ✅ |
| 5  | Collapse AI panel + "still missing" line | ✅ |
| 6  | Upload clarity (clickable/vault-aware drop, any-format copy) | ✅ |
| 7  | Key facts & dates strip (expiry flags + on-device auto-fill) | ✅ |
| 8  | On-device OCR for scanned PDFs (Tesseract.js) | ✅ code / ⚠️ needs live test |

Verification note: I can fully drive **no-vault** flows in a browser. **Vault** flows (File System Access API) need a real folder + user gesture + real PDFs, so those I verify by static code inspection + the parts observable without FSA; anything I couldn't exercise live is called out per phase.

---

## Phase log

<!-- outcomes appended below as each phase completes -->

### Phase 1 — Smarter filename classification ✅
**Changed:** `index.html` — (a) dropped the over-broad `approval[ _-]?notice` alternative from the `h1b` pattern (line ~238); (b) rewrote `classify()`'s regex step from "first category in order wins" to "most-specific match wins" (longest matched substring; ties keep the earlier category).
**Verified:** extracted the *actual* 16 category patterns from `index.html` and ran them through the new algorithm in Node (couldn't use the in-app browser — it blocks `file://` and a proxy 401s localhost). 10/10 cases pass:
- `..._Resume_H1B.pdf` → **resume** (was h1b) ✓ — your reported bug
- `I-140-Approval-Notice-I797C.pdf` → **i140** (was h1b) ✓ — your reported bug
- `I-797A Approval Notice.pdf` & `H-1B Approval I-797A (2024).pdf` → **h1b** ✓ — real approvals still classify correctly (no regression)
- passport / i94 / w2 / transcript / empletter unchanged ✓ ; `random_scan_001.pdf` → unsorted (null) ✓ — exactly what Phase 1b will catch.
**Caveat:** none. Logic verified against real patterns.

### Phase 1b — Local on-device content fallback ✅
**Changed:** `index.html` — added `CONTENT_HINTS` (strong per-category text tokens) + `sortRemainingByContent()` (reads each still-unsorted PDF's text via the existing local `extractText()`/pdf.js, matches the most-specific token, sets the category, and in a vault physically moves the file with `moveInVault`). Wired to run automatically after every add (`addFiles`) and vault scan (`scanVault`), guarded so it only touches unsorted PDFs, reads each file at most once per session, and can't recurse. Added a manual **"🔎 Sort remaining by contents"** button in the Other-files box. **No `callLLM`, no network — nothing leaves the device.**
**Verified:** (a) extracted the real inline `<script>` (~35k chars) and `node --check` → **SYNTAX_OK** (all five edits parse). (b) Content-token matching unit-tested on representative document texts → 5/5: I-140-approval text → **i140**, H-1B/I-129 text → **h1b**, pay stub → **paystubs**, employment letter → **empletter**, unrelated → unsorted.
**Caveat:** the live end-to-end read of a real PDF needs the app actually running in a browser (blocked in this sandbox: no `file://`, localhost 401s) — that's manual-verification step 2 for you at the laptop. Token map is intentionally conservative (dropped weak hints like bare degree words) to avoid mis-sorting; anything it gets wrong is still fixable via the Phase 2 move dropdown.

### Phase 2 — Per-file "move to another category" control ✅
**Changed:** `index.html` — every file inside a category card now renders a compact `<select data-move>` listing all categories with the current one preselected (`card()`), plus a `render()` handler that on change sets the override, and in a vault physically relocates the file via the existing `moveInVault()` then re-scans (so the move sticks across reloads). Also added `.files select` to the print-hidden CSS so dropdowns don't show on printed checklists.
**Verified:** `node --check` on the real inline script → **SYNTAX_OK**; source assertions confirm the dropdown is built from `categories`, preselects the current category, and carries the `data-move` key → 3/3 PASS.
**Caveat:** clicking the dropdown to trigger an actual vault file move needs the app running with a real folder (sandbox can't) — manual-verification step 3.

### Phase 3 — Duplicate "already exists" warning ✅
**Changed:** `index.html` — `fileIntoVault()` now resolves each file's destination folder, probes for a same-name file first (`existsInVault()`), and if any clash, shows one `confirm("These file(s) already exist… Overwrite?")`. OK replaces; Cancel keeps the existing files and skips just those. Status line reports `Filed N · replaced R · skipped S (already existed)`. The non-vault "check files" path (`addFiles`) now notes when same-name files were already in the view instead of silently dropping them.
**Verified:** `node --check` → **SYNTAX_OK**; source assertions confirm existence probe, clash collection, overwrite confirm, skip-on-cancel, and the replaced/skipped reporting → 5/5 PASS.
**Caveat:** the modal itself fires only against a real vault folder (needs FSA + app running) — manual-verification step 4.

### Phase 4 — Browsable package output ✅
**Changed:** `index.html` — added `savePackageToFolder()` (pick a folder → creates `H1B-Package_<date>/` → writes each package file loose). In the Build-package handler's no-vault branch, if the browser supports folder-writing it now asks "Save as individual files so you can open them without unzipping? (Cancel = .zip)". OK writes loose browsable files; Cancel or unsupported browser → the original `.zip` download, unchanged. Vault path untouched.
**Verified:** `node --check` → **SYNTAX_OK**; assertions confirm the helper, the folder picker, the loose-files offer preceding the zip, and the intact zip fallback → 4/4 PASS.
**Caveat:** picking a folder needs the app running (FSA + user gesture) — manual-verification step 5.

### Phase 5 — Collapse AI panel + "still missing" line ✅
**Changed:** `index.html` — the AI Assistant panel body is now wrapped in a `<details>` collapsed by default; the header became a `<summary>` reading "optional · sends data off your device · click to expand. You don't need this to see what's missing or to move files." Logic unchanged — nothing is sent unless you expand it, paste a key, and click. Added a `#missing` line under the progress bar that render() keeps current: **"Still to add (required): …"** (the shortfall categories) or **"✓ All required documents are in."** — so "what's left" is answered with zero AI.
**Verified:** `node --check` → **SYNTAX_OK**; assertions confirm the `<details>`/`<summary>` open and close exactly once (balanced, panel won't break layout), the `#missing` element exists, and render() populates it from the required-shortfall list → 6/6 PASS.
**Caveat:** none material; visual collapse confirmed by structure. Live look is manual-verification step 6.

### Phase 6 — Upload clarity & discoverability ✅
**Changed:** `index.html` — (1) the drag-drop box is now **clickable** and **vault-aware** via a new `intake()` router: with a vault, dropped/clicked files are saved & sorted (with the Phase 3 dup check); without one, they load into the view only. (2) The box **relabels itself** based on vault state ("click to add … saved & sorted into your vault" vs "click to check … nothing is saved yet"), kept in sync from `setVaultState()`. (3) Copy now states plainly that **any file type** works — PDFs, photos (JPG/PNG/HEIC), Word/Excel, scans, ZIPs — and what merges vs. is included separately. (4) A no-`accept` comment marks the pickers intentionally unrestricted. (5) The summary hint now points to the per-file move dropdown instead of "Other files".
**Verified:** `node --check` → **SYNTAX_OK**; assertions confirm vault routing, click handler, drop→intake, vault-aware label, any-format copy, label refresh on vault change, and the fallback input → 7/7 PASS.
**Caveat:** the actual click→picker and the label flip need the running app (FSA) — manual-verification step 7.

---

## Final hand-off — all phases ✅ (verified as far as this sandbox allows)

**Shipped (all in `index.html`, no new libraries, no build step):**
1. Smarter filename sorting — résumé no longer lands in H-1B; I-140 no longer lands in H-1B.
1b. Local on-device content fallback — badly-named PDFs sorted by their text in your browser, **nothing uploaded**.
2. Per-file "move to another category" dropdown on every file (vault moves are physical + durable).
3. Duplicate "already exists — overwrite?" prompt when filing into the vault; a note on the no-vault path.
4. Build-package can save **loose browsable files** to a folder you pick (no manual unzip), zip still the fallback.
5. AI panel **collapsed by default** + a plain "Still to add (required): …" line so you never need AI to see what's left.
6. Upload box is **clickable + vault-aware** with clear "any format" copy.

**How it was verified:** the in-app browser can't run this app (`file://` blocked; a proxy 401s localhost), so I verified with Node instead — the real inline script passes `node --check` after **every** phase, Phase 1's classifier was run against the **actual** category patterns extracted from the file (10/10), and each phase's logic has targeted assertions/unit tests (all PASS).

**What still needs YOU at the laptop (needs a real Chrome + vault folder + real PDFs — File System Access API can't run headless here):** the 7 manual steps in the plan's Verification section — most importantly: create a vault, drop your real résumé / I-140 / I-797A and confirm the categories; rename an I-140 to `scan_001.pdf` and confirm the on-device content read still files it as I-140 with **no network request** in DevTools; and test a duplicate re-add for the overwrite prompt.

**Deferred / not touched:** packaging engine, IndexedDB vault restore, AI request code, and the pre-existing "same filename collides in `overrides`" limitation (documented, out of scope).

---

### Phase 7 — Key facts & dates strip ✅ (added later at user request)
**Why:** the user shared a reference tracker that surfaces passport expiry, I-94 admit-until, status valid-until, etc. up top, so at a glance you can tell what's stale and needs re-uploading (e.g. an expired I-94).
**Changed:** `index.html` — new "Key facts & dates" panel above the checklist with editable fields (current status, title, status valid-until, I-94 admit-until, passport №, passport expiry). Fields persist to `localStorage` (`h1b_facts`) and into the Save/Load setup file. Each date shows a live **flag**: green "N days left", amber within the warning window (I-94 & status ≤60d, passport ≤183d), red "expired". A **"Needs attention"** list turns expiry into actions ("I-94 admit-until has passed — re-upload a current I-94 from the CBP site"). An **✨ Auto-fill from my documents** button reads loaded I-797A / I-94 / passport PDFs **on your device** (pdf.js) and best-effort extracts the dates, then you correct them — no upload.
**Verified:** `node --check` → **SYNTAX_OK**; 5/5 structural assertions (panel, auto-fill button, load-init, setup save+restore of `facts`); date parser 4/4 on MM/DD/YYYY, YYYY-MM-DD, and "Mon D, YYYY".
**Caveat:** auto-fill only works on **text-based** PDFs — scanned/photo passports & many I-94 images have no readable text, so those stay manual (by design; the panel says so). Live extraction from a real PDF needs the running app.

### Phase 8 — On-device OCR for scanned PDFs ✅ (code) / ⚠️ needs your live test
**Why:** the user's real I-140 (`test010.pdf`) is a **scanned image** (Form I-797C, no text layer), so Phase 1b content-sort and Phase 7 auto-fill both got nothing to read. Confirmed by inspecting the file.
**Changed:** `index.html` — added **Tesseract.js** (CDN) + `ocrText()` (renders PDF pages to canvas and OCRs them **in the browser, nothing uploaded**) + `extractTextSmart()` (fast embedded-text first, OCR fallback only when explicitly invoked). Manual **"Sort remaining by contents"** and **"Auto-fill from my documents"** now OCR scanned PDFs (with per-page progress in the status line). Auto-on-drop stays text-only (fast) so dropping many files isn't slow.
**Verified:** `node --check` → **SYNTAX_OK**; 5/5 wiring assertions (library loaded, canvas+recognize, OCR fallback, both call sites).
**⚠️ Needs live testing by you — two real risks I can't check here:**
1. **Tesseract may be blocked from a raw `file://` double-click** (browser worker/CORS security). If OCR does nothing when you open the file directly, **serve it over http** — e.g. `python3 -m http.server` in the folder, then open `http://localhost:8000` — or host on GitHub Pages. Then retry Auto-fill / Sort-by-contents.
2. OCR accuracy on your scan quality is unknown — treat results as "auto-fill, then confirm."









