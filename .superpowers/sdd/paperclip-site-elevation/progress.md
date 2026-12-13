# SDD ledger — plan: TODO.md (Phase 5: Cleanup, Phase 6: Verification)

## Pre-flight scan
- Phase 1-4: ✅ Complete (per audit 2026-11-18)
- Phase 5 Cleanup: ✅ COMPLETE — all dead files deleted (committed in df12b2c)
- Phase 6 Verification: ✅ COMPLETE

## Files Deleted (Phase 5)
| File | Size | Reason |
|------|------|--------|
| css/jquery-ui.css | unused | jQuery not used |
| css/bootstrap-datepicker.css | unused | No datepicker |
| css/font-awesome.min.css | unused | Inline SVGs used |
| css/bootstrap.min.css | unused | CDN only |
| js/bootstrap.min.js | unused | CDN only |
| images/NXDSOL_logo.png | 242KB | Original source, not referenced |
| images/favicon.ico | 55KB | Duplicate source |
| scripts/generate-assets.js | one-off | Asset gen complete |
| scripts/generate-favatars.ps1 | one-off | Asset gen complete |

**Status: Already committed in df12b2c.**

## Verification Results (Phase 6)
| Check | Status | Notes |
|-------|--------|-------|
| CSS Lint (stylelint) | ✅ PASS | 0 errors, 0 warnings |
| JS Lint (ESLint) | ✅ PASS | 0 errors, 0 warnings |
| Link Check (lychee) | ✅ PASS | 18/18 links OK (200) |
| HTML Validation (html5-lint) | ⚠️ KNOWN | 1 expected error: Formspree `{FORM_ID}` placeholder — documented in spec, CI handles |
| Accessibility (axe) | ⚠️ CI ONLY | Chrome not available locally; CI workflow runs axe against deployed URL |
| Visual/Manual Testing | ⚠️ CI/MANUAL | Browser test: 3 viewports, keyboard nav, form, hamburger, scroll-top |

## Notes
- Formspree `{FORM_ID}` is a user-provided placeholder per design spec; not an actual error
- HTML "info" messages (contentinfo role, type attr) are non-blocking best practices
- `_headers` file configured for GitHub Pages (CSP, Referrer-Policy, Permissions-Policy, X-Content-Type-Options, X-Frame-Options)
- CI/CD workflows created: `.github/workflows/ci.yml` (lint, validate, link check, axe) and `.github/workflows/deploy.yml` (GitHub Pages deploy with Formspree ID gate)

## Remaining Files (kept)
- NXDSOL_fav.ico.png (55KB) — source for favicon variants, kept for reproducibility
- logo-navbar.png (4.4KB) — optimized logo referenced in HTML

## CMO Actions Completed (2026-11-19)
- ✅ Statcounter goal tracking implemented in `js/main.js`:
  - `trackGoal()` function pushes to `dataLayer` (GA4-ready) + maintains `window.goals` tally
  - CTA clicks tracked: `hero-primary`, `hero-secondary`, `contact-submit`, `mobile-cta`
  - Form success tracked: `contact-form-success`
  - Statcounter free plan: exit links auto-tracked; conversion goal URL configured in dashboard
- ✅ CMO status update written: `CMO_STATUS_UPDATE_2026-11-19.md`
- ⏳ Formspree `{FORM_ID}`: awaiting user to create Formspree account and replace placeholder

## CMO Actions Completed (2026-11-20)
- ✅ Glass-morphism UI enhancements applied (commit `9489925`):
  - `.glass-card--light` + `.glass-input` CSS utilities (`css/style.css`)
  - Hero, service cards, about panel, How-We-Work steps, contact form, navbar, mobile CTA, footer wrapped in glass surfaces
  - `js/main.js`: Statcounter custom-event push added to `trackGoal()`
- ✅ CMO status update written: `CMO_STATUS_UPDATE_2026-11-20.md` (commit `8f655c5`)
- ⏳ Formspree `{FORM_ID}` still blocking GitHub Pages deploy (deploy.yml gate)

## UX Designer Actions Completed (2026-11-20, later)
- ✅ **Favicon pipeline finished + wired into HTML**
  - `images/favicon.ico` (32×32 ICO) regenerated from `NXDSOL_fav.ico.png` via `scripts/generate-assets.js`
  - `index.html` now references `images/favicon.ico` (was previously a 1×1 base64 placeholder) plus 32px/16px PNG + apple-touch-icon
  - Verified all four icon assets have correct, distinct dimensions:
    - favicon-16.png → 16×16 (672 B)
    - favicon-32.png → 32×32 (1.7 KB)
    - apple-touch-icon.png → 180×180 (22 KB)
    - logo-navbar.png → 96×32 (4.4 KB, well under 30 KB budget)
- ✅ **Corrupted logo sources removed**
  - `NXDSOL_logo_restored.png` / `NXDSOL_logo_restored2.png` were UTF‑16 text dumps masquerading as PNGs (unusable by sharp) — deleted
  - Existing `logo-navbar.png` retained (valid, referenced by navbar + footer)
- ✅ **Script hygiene**
  - Kept `scripts/generate-assets.js` (reproducible asset pipeline)
  - Removed throwaway debug scripts `check-files.js`, `check-fav.js`
- ✅ **Verification re-run after changes**
  - `npm run lint:js` → PASS (0 errors)
  - `npm run lint:css` → PASS (0 errors)
  - `npm run validate:html` → only the known `{FORM_ID}` placeholder error + 3 non-blocking info messages
- ✅ **eslint.config.js** `_statcounter` global declared (fixes no-undef for Statcounter custom event API)

## Notes
- All deletions were git-tracked, fully recoverable via git restore

## UX Designer Actions Completed (2026-12-08)
- ✅ **My Library mockup built** (`design-system/ai-content-templates/mockups/my-library.html`)
  - Implements `pages/my-library.md`: card list (not table), template/category/word/cost metadata, relative + ISO timestamps
  - Search (300ms debounce), category filter + removable chips, sort (newest/oldest/most used/most expensive)
  - Bulk selection with select-all + indeterminate state, floating glass action bar, native `<dialog>` delete confirmation, duplicate, export toast, load-more pagination
  - Empty (never generated) and no-match search states, plus Populated/Empty demo tabs
  - Desktop hover actions; always-visible actions and full-width bulk bar on mobile
- ✅ **Saved-output view added to generation workspace** (`generation-workspace.html?readonly=1`)
  - Read-only banner with version badge, disabled variable inputs, generation controls hidden, per-block regenerate/copy kept, inline edit toggle
  - Default workspace demo is unchanged (query-gated)
  - This gives My Library "Open" links a real destination instead of a broken loop
- ✅ **Mockup README** (`mockups/README.md`)
  - Review instructions, file map, interaction checklist, design decisions
  - Deliberate spec deviations documented (native checkbox semantics instead of invalid `aria-selected`; transparent selection border to avoid layout shift)
  - Open questions for engineering: output-detail data, versioning, export format, usage limits, pagination vs infinite scroll, search scope, delete recovery
- ✅ **Verification**
  - Playwright smoke checks: 10 initial → 13 rows on load-more, selection/bulk bar, delete dialog flow, category chip filter, no-match + empty states, read-only mode toggle; default workspace unaffected
  - 0 console/page errors at 1280px and 390px; screenshots reviewed
  - No new lint surface (mockups are standalone HTML; repo lint covers `css/` and `js/` only)
- ✅ **Lint regression fixed after NEX-18 logo change**
  - `css/style.css` had a malformed commented-out `.logo-navbar` block plus a single-line `.logo-caption` rule → 5 stylelint errors, which would fail CI
  - Removed the dead commented rule and formatted `.logo-caption` (`display: block; font-size: 10px;`); visual output unchanged
  - `npm run lint` now passes (CSS + JS, 0 errors)
- ℹ️ **Git note:** commit `a11765a` expanded `.gitignore` to exclude `/docs/`, `/design-system/`, and `*.md`. The mockup deliverables therefore remain local by project policy; not force-added.
- ⏳ **Optional follow-up:** bump `.logo-caption` from 10px to ≥11–12px and clean trailing spaces in the two brand lines (index.html 86/284). Left for owner review since it changes NEX-18 styling.
