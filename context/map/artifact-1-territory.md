# Territory Map — wordpress-develop (Git History Analysis)

> Artifact 1 of the repo map. Derived from git history, not from reading source.
> Generated: 2026-07-05. Branch: `trunk`.

## 1. Methodology & Noise Filters

**Timeframe:** last 12 months (July 2025 → July 2026).
**Volume:** 1,686 commits; 7,103 raw file changes; 6,273 after filtering.

**Filtered out as noise (excluded from all rankings and co-change analysis):**

- Translations: `*.po`, `*.mo`, `wp-content/languages/`
- Third-party/vendored JS: `src/wp-includes/js/`
- Built/generated assets: `*.min.js`, `*.min.css`, `*.map`, `build/`
- Lockfiles & manifests: `package-lock.json`, `package.json`, `composer.json`, `composer.lock`, `node_modules`
- Config: `phpunit.xml*`, `Gruntfile.js`, `webpack.config.js`, `wp-config-sample.php`, `wp-tests-config-sample.php`, `.github/`
- Release heartbeat: `src/wp-includes/version.php` (excluded from co-change analysis; it pairs with everything)
- Auto-regenerated fixture: `tests/qunit/fixtures/wp-api-generated.js` (excluded from co-change analysis)

**Co-change analysis additionally excluded:**

- Bulk commits touching > 15 files (mass refactors, package syncs)
- Commits whose subject matches: bump, version update, coding standards, whitespace, code format, spelling, typo fix, about page, update editor packages, npm audit

**Metric caveat:** raw file-change counts are distorted by bulk adds. Example: `src/wp-includes/images/icon-library/` + `src/wp-includes/icons/library/` show ~670 file changes but only a handful of commits (a new SVG icon library landing). Directory ranking below therefore uses **distinct commits touching the directory**, which is the honest "frequently modified" metric.

## 2. Main Centers of Activity

### Quarterly commit trend (author-date buckets)

| Quarter | Commits | Dominant modules (distinct commits) |
|---|---|---|
| 2025-Q3 (from Jul 5) | 281 | wp-includes 148 · tests 95 · wp-admin 60 |
| 2025-Q4 | 447 | wp-includes 256 · tests 165 · wp-admin 91 |
| 2026-Q1 | 611 | wp-includes 346 · **wp-admin 183** · tests 164 — peak quarter; the admin refresh (CSS + wp-admin/includes) crests here |
| 2026-Q2 | 320 | wp-includes 185 · tests 170 · wp-admin 58 — volume halves; real-time collaboration removed from core (2026-05-08) |
| 2026-Q3 (to Jul 5) | 27 | — (partial) |

`src/wp-includes` dominates every quarter. The 2026-Q1 spike is where wp-admin briefly outpaces tests — consistent with the admin UI refresh noted below.

### Directory ranking (distinct commits, 12 months)

| # | Directory | Commits | Architectural role |
|---|---|---|---|
| 1 | `src/wp-includes` | 676 | **Core.** Shared PHP APIs (posts, users, media, formatting, hooks) loaded on every request. Dominates all activity. |
| 2 | `src/wp-admin/includes` | 216 | **Admin panel logic.** List tables, upgraders, dashboard, plugin/theme management APIs. |
| 3 | `src/wp-admin/css` | 124 | **Admin styling.** `common.css`, `forms.css`, `list-tables.css` — churn indicates an active admin UI refresh. |
| 4 | `src/wp-admin` | 113 | **Admin page controllers** (`edit.php`, `options-*.php`). |
| 5 | `tests/phpunit/tests/rest-api` | 88 | Test mirror of #7. |
| 6 | `tests/phpunit/tests` | 87 | General core unit tests. |
| 7 | `src/wp-includes/rest-api/endpoints` | 84 | **REST API controllers** — the machine interface powering the block editor and headless use. |
| 8 | `src` (root) | 47 | **Bootstrap** — chiefly `wp-settings.php`, the load-order spine. |
| 9 | `src/wp-includes/assets` | 44 | Generated `@wordpress/*` package manifests (Gutenberg syncs). |
| 10 | `tests/phpunit/tests/dependencies` | 42 | Tests for the script/style dependency system. |
| 11 | `src/wp-includes/html-api` | 42 | **HTML API** (`WP_HTML_Tag_Processor` etc.) — newer, actively developed HTML parser. |
| 12 | `src/wp-includes/block-supports` | 41 | Server-side block feature rendering (typography, spacing, layout). |
| 13 | `src/wp-includes/css` | 40 | Front-end core stylesheets. |
| 14 | `tests/phpunit/tests/block-supports` | 34 | Test mirror of #12. |
| 15 | `tests/qunit/fixtures` | 31 | REST schema snapshot regeneration (endpoint-change canary). |
| 16 | `tests/phpunit/includes` | 30 | Test framework itself. |
| 17 | `tests/phpunit/tests/blocks` | 29 | Block registration/parsing/rendering tests. |
| 18 | `tests/phpunit/tests/html-api` | 27 | Test mirror of #11. |
| 19 | `tests/phpunit/tests/admin` | 27 | Tests for wp-admin includes. |
| 20 | `tools/gutenberg` | 26 | Gutenberg→core package sync tooling. |

### File ranking (commits modifying the file)

| # | File | Changes | Role |
|---|---|---|---|
| 1 | `src/wp-includes/script-loader.php` | 63 | Registers every core script/style + dependencies. Touched by nearly any JS/CSS-facing change. |
| 2 | `src/wp-includes/version.php` | 40 | Version bumps (release cadence — not feature work). |
| 3 | `src/wp-includes/post.php` | 38 | Post/content API. |
| 4 | `src/wp-includes/default-filters.php` | 38 | The hook wiring diagram for all of core. |
| 5 | `src/wp-includes/functions.php` | 37 | Core utility grab-bag. |
| 6 | `src/wp-includes/media.php` | 32 | Images, attachments, responsive images. |
| 7 | `tests/qunit/fixtures/wp-api-generated.js` | 31 | Auto-regenerated REST schema fixture. |
| 8 | `src/wp-admin/css/common.css` | 31 | Base admin stylesheet. |
| 9 | `src/wp-settings.php` | 30 | Bootstrap load order — every new core file is `require`d here. |
| 10 | `tests/phpunit/tests/dependencies/scripts.php` | 29 | Tests for #1. |
| 11 | `src/wp-includes/formatting.php` | 29 | Sanitization/escaping/formatting. |
| 12 | `src/wp-includes/class-wp-theme-json.php` | 29 | `theme.json` global styles engine (block themes). |
| 13 | `src/wp-admin/css/list-tables.css` | 27 | Admin list-screen styling. |
| 14 | `src/wp-includes/assets/script-loader-packages.min.php` | 26 | Generated `@wordpress/*` manifest. |
| 15 | `src/wp-includes/class-wp-scripts.php` | 24 | Script dependency/enqueue class. |
| 16 | `src/wp-admin/css/forms.css` | 24 | Admin form styling. |
| 17 | `tests/phpunit/tests/theme/wpThemeJson.php` | 21 | Tests for #12. |
| 18 | `src/wp-includes/user.php` | 21 | Users, roles, auth helpers. |
| 19 | `src/wp-includes/general-template.php` | 21 | Template tags (`wp_head`, `bloginfo`, …). |
| 20 | `tests/phpunit/tests/template.php` | 20 | Template hierarchy tests. |

**Structural summary:** activity concentrates in (a) `wp-includes` shared core — with the script/style dependency system as the single hottest subsystem, (b) the block editor's server side (theme.json, block-supports, HTML API, package syncs), and (c) an admin CSS refresh. Test directories mirror source almost 1:1 — core convention is tests-accompany-code in the same commit.

## 3. Logical Coupling (Co-changes)

### Cross-area coupling (commits touching two architectural areas at once)

| Coupling | Commits | Meaning |
|---|---|---|
| `wp-admin` ↔ `wp-includes` | 79 | ~1 in 12 substantive commits crosses the admin/core boundary. |
| `src` root ↔ `wp-includes` | 59 | New/split core files must be manually registered in `wp-settings.php`. |
| `wp-includes` ↔ `rest-api/` | 44 | Internal APIs and their REST exposure evolve together. |
| `wp-includes` ↔ blocks/block-supports | 37 | Block features lean on general core APIs. |
| `wp-admin/css` ↔ `wp-includes` | 22 | Admin styling changes reach into shared includes. |

### Coupling group A — parallel asset-loading implementations (HIGHEST drift risk)

- `class-wp-scripts.php` ↔ `class-wp-styles.php`: **13 co-commits**
- `class-wp-script-modules.php` ↔ `class-wp-scripts.php`: **7 co-commits**
- Cross-test evidence: `tests/dependencies/scripts.php` ↔ `class-wp-styles.php` (8) and `tests/dependencies/styles.php` ↔ `class-wp-scripts.php` (8) — tests for one system change when the *other* changes.

**Hypothesis:** `WP_Scripts` and `WP_Styles` are near-copies of the same dependency-resolution logic (both subclass `WP_Dependencies`), and `WP_Script_Modules` is a third parallel system for ES modules. Behavioral consistency across the three is maintained purely by contributor discipline — no shared mechanism enforces it.
**Split-state risk:** HIGH. A fix applied to scripts but not styles (or not modules) works in isolation and diverges silently; breakage surfaces for a different audience (theme devs vs. block editor) far from the cause.

### Coupling group B — internal API ↔ REST mirror (HIGH, asymmetric drift risk)

- `post.php` ↔ `rest-api.php`: 9 · `option.php` ↔ `rest-api.php`: 7 · `option.php` ↔ `post.php`: 8
- `media.php` ↔ `rest-attachments-controller.php`: 5
- `default-filters.php` ↔ `tests/rest-api/rest-schema-setup.php`: 7
- Canary: `tests/qunit/fixtures/wp-api-generated.js` regenerated 31× — every endpoint/schema change forces it.

**Hypothesis:** REST controllers duplicate knowledge held by the internal PHP APIs (fields, sanitization, capabilities). Semantics changes in post/option/media force matching controller + schema-fixture updates.
**Split-state risk:** HIGH and asymmetric — internal-API change without REST update is invisible until an API consumer (notably the block editor, which runs entirely on REST) hits it. Capability-check divergence between the admin path and the REST path is a potential security divergence.

### Coupling group C — manual registration ("wiring tax", LOW drift risk but mandatory)

- `default-filters.php` ↔ `wp-settings.php`: 9
- `default-filters.php` ↔ `rest-api.php` (7), `script-loader.php` (6), `post.php` (6), `comment.php` (6)

**Hypothesis:** no autoloading, no self-registration — every new core feature must be manually `require`d in `wp-settings.php` and hooked in `default-filters.php`. This is a convention-enforced coupling with *every* feature in core.
**Split-state risk:** LOW-MEDIUM — forgetting the wiring usually fails loudly. Residual risk: code edited under the assumption of a hook registration that was later moved/removed; only runtime behavior catches it.

### Coupling group D — features smeared across layers (MEDIUM risk, grows post-stabilization)

- Collaboration feature (**REMOVED from core 2026-05-08**, "Remove real-time collaboration" + RTC file deletion; `wp-includes/collaboration.php` no longer on disk): while in flight it coupled `wp-admin/options-writing.php` ↔ `collaboration.php` (6–7); also ↔ `rest-api.php`, `post.php`, autosaves REST controller (5–6 each). Kept as evidence of the smearing pattern — and its removal itself touched every one of those layers.
- Connectors feature: `class-wp-connector-registry.php` ↔ `connectors.php` (9) — both still on disk
- AI client: `ai-client/class-wp-ai-client-prompt-builder.php` ↔ its test (7) — still on disk

**Hypothesis:** core has no feature-module structure, so in-flight features scatter by *layer* (admin screen + includes file + REST plumbing + controller) instead of cohering by domain.
**Split-state risk:** MEDIUM now, rising once the feature stabilizes and commit discipline relaxes. Classic failure: admin setting no longer mapping to real behavior, or capability checks differing between admin and REST paths. The collaboration removal confirms the pattern cuts both ways: unwinding a smeared feature requires touching all layers.

### Coupling group E — option declaration triple (MEDIUM risk)

- `wp-admin/includes/schema.php` ↔ `wp-includes/option.php`: 6 · `schema.php` ↔ `wp-admin/options.php`: 6

**Hypothesis:** a new option is declared in three places: install-schema default, options API handling, options-screen allowlist.
**Split-state risk:** defaults diverging between fresh installs and upgraded sites.

### Non-risk couplings (for completeness)

- `PHPMailer.php` ↔ `POP3.php` ↔ `SMTP.php` (5 each): vendored library synced as a unit from upstream. Do not edit; update via upstream sync only.
- `assets/script-loader-packages.min.php` ↔ `assets/script-modules-packages.min.php` (10): both generated by the Gutenberg package sync. Never hand-edit.

## 4. Operational Guidelines

**When modifying, apply extreme caution to:**

1. **`class-wp-scripts.php` / `class-wp-styles.php` / `class-wp-script-modules.php`** — treat as a triad. Any behavioral change to one: check whether the same logic exists in the other two and whether the fix must be mirrored. Run `tests/phpunit/tests/dependencies/` AND `tests/phpunit/tests/script-modules/` regardless of which one you touched.
2. **`post.php`, `option.php`, `media.php` semantics changes** — check the corresponding REST controller in `src/wp-includes/rest-api/endpoints/` for duplicated assumptions (fields, sanitization, capability checks). Expect `tests/qunit/fixtures/wp-api-generated.js` to need regeneration if schemas change. Capability logic MUST stay identical between the admin path and the REST path.
3. **Adding/moving/splitting any core file** — requires manual registration: `require` in `src/wp-settings.php`, hooks in `src/wp-includes/default-filters.php`. Neither is optional; nothing else registers the file.
4. **`script-loader.php`** (hottest file in the repo, 63 changes/yr) — high merge-conflict surface; rebase frequently, keep changes minimal and isolated.
5. **Adding a new option** — three declaration points: default in `wp-admin/includes/schema.php`, handling in `wp-includes/option.php`, allowlist in `wp-admin/options.php`. Verify fresh-install and upgrade paths produce the same default.
6. **In-flight cross-layer features (`connectors.php`, `ai-client/`)** — a change to the includes file likely implies changes to its admin screen and REST controller; grep for the feature name across `src/wp-admin/` and `src/wp-includes/rest-api/` before considering the change complete. (`collaboration.php` was removed from core on 2026-05-08 and is no longer a live coupling.)
7. **Never hand-edit generated artifacts:** `src/wp-includes/assets/*-packages.min.php`, `tests/qunit/fixtures/wp-api-generated.js`, anything under `src/wp-includes/js/` (vendored), `src/wp-includes/PHPMailer/` (vendored).
8. **Test-with-source convention** — core expects tests in the same commit as the change; the test directory mirroring in §2 is the norm, not a coincidence. A source change without its mirrored test change is a review flag.

---

*Verification note (2026-07-05):* independently re-run against fresh git history. Commit volume (1,686) and directory ranking reproduce exactly; file ranking order reproduces, with per-file commit counts within ±1 (e.g. `script-loader.php` re-measures at 62 vs 63 — rolling 12-month window boundary noise). Co-change pair counts likewise reproduce within ±1 (filter-reproduction noise); all named couplings confirmed, including scripts↔styles (13), scripts↔script-modules (7), connector-registry↔connectors (9). All coupled files verified present on disk except `src/wp-includes/collaboration.php`, which was removed from core on 2026-05-08 — group D and guideline 6 updated accordingly. Quarterly trend section added.
