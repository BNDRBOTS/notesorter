Local-first, installable Progressive Web App (PWA) for organizing unstructured dumps into dynamically spawned categories (0 up to 10) with strict isomorphic normalization, pre-save preview, multi-factor classification, and 100% retention enforcement at the 10-category cap.

## Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Self-contained application (HTML, CSS, JS, local persistence, PWA lifecycle hooks). |
| `manifest.webmanifest` | Web App Manifest (`display: standalone`, relative `./` scope and `start_url`, BNDR icons). |
| `sw.js` | Offline-first Service Worker (`CACHE_NAME = 'bndr-note-sorter-pwa-v1'`, network-first navigation with cached `./index.html` fallback, stale-while-revalidate static assets). |

## Source-Faithful Behavior

- **Zero-Start Dynamic Categories:** Initializes with `0` notes and `0` categories (expandable up to `HARD_CAP = 10`, configurable in **Categories**). Categories can be renamed, edited by keyword list, added manually, or removed all the way back to `0`.
- **Structural Segmentation (`segmentDump`):** When enabled, separates distinct subjects across explicit dividers (`---`, `***`, `===`) and blank-line boundaries while keeping fenced code blocks, balanced JSON objects/arrays, Markdown headings with their bodies, bullet/numbered lists, transcripts, and continuation blocks intact.
- **Strict Isomorphic Normalization (`isomorphicNormalize` / `verifyIsomorphism`):** Normalizes JSON objects/arrays into uniform `key: value` / `• item` lines and strips Markdown syntax chrome (`#`, `**`, `*`, `__`, `~~`, backticks, fences, `>` quotes, `[label](url)` → `label (url)`) into one uniform plain-structured format without altering wording or nuance. Verifies 100% alphanumeric semantic token retention (falls back to raw text on mismatch) and retains untouched raw dumps behind **View original text** (preview) and **Original** (saved notes).
- **Preview Before Saving & Approval-Gated Spawning:** Clicking **Preview & sort** (or `Ctrl`/`Cmd + Enter`) displays every identified note with its confidence badge, category chips, **↑ Merge with previous**, and **View original text**. Unmatched notes propose a dynamically extracted category name (`suggestName`) and seed keywords (`extractSalientTerms`); new categories are created only when explicitly checked/approved by the user.
- **Multi-Factor Classification (`scoreAll` / `classifySegment`):** Scores each note across positional keyword/phrase hits (1.5× heading/first-line boost), signal breadth, note-length normalization, dynamic structural format signatures (`formatTags` matched against live category corpora), IDF-weighted learned terms from manual refiles, and live corpus vocabulary overlap. Outputs three confidence states: **Strong match** (requires corroborated multi-signal dominance + density, or short unambiguous ≤6-word fragment), **Uncertain match** (surfaces runner-up alternatives), and **No suitable category**.
- **Cap-10 Forced-Retention Recalculation (`recalculateAllAtCap`):** When `cfg.cats.length >= cfg.cap` (10), recalculates unplaced and auto-filed notes across existing categories using full multi-factor + corpus affinity (with least-populated fallback on zero overlap), preserving manual placements and enforcing 100% note retention.
- **Local Storage, Backup/Restore & Clear All:** Persists to `localStorage` under `bndr_note_sorter_v1` (with one-time migration from legacy `ns1` if present; max 30,000 chars per note). Includes JSON **Copy backup**, two-tap **Restore…** (accepts `bndr-note-sorter` and legacy `note-sorter` backups), **Re-sort auto-filed notes**, single-note Undo, and two-tap **Clear all** with Undo.

## Hosting on GitHub Pages (No GitHub Actions)

1. Place `index.html`, `manifest.webmanifest`, and `sw.js` in the repository root (or a dedicated subfolder).
2. Open **Settings → Pages → Build and deployment → Source: Deploy from a branch** (`main`, `/ (root)`).
3. Open the published HTTPS URL and click **Install** (when prompted by the browser) or use **Add to Home Screen**.
aging taxonomy or losing context.
