# Repo Map — wordpress-develop

> Synthesis of three verified artifacts (territory · structure · contributors), all on the same
> 12-month window (2025-07-05 → 2026-07-05), trunk @ 7.1-alpha. Verified 2026-07-05.
> Details live in `artifact-1-territory.md`, `artifact-2-structure.md`, `artifact-3-contributors.md`.

## 1. TL;DR

This is WordPress core development trunk: 1,275 PHP files in `src/`, no autoloader, no namespaces — every request boots the *entire* core via `wp-settings.php` (~320 requires) before any routing, and all dependency edges are `require` statements plus global function calls. Work concentrates in `wp-includes` (676 of 1,686 commits this year), with the script/style dependency system as the single hottest file cluster, plus the block editor's server side (theme.json, HTML API, REST) and an admin CSS refresh that peaked in 2026-Q1. The sanctioned layering (`wp-admin` consumes `wp-includes`; plugins/themes reach back only through hooks) is violated by 44 hidden `wp-includes → wp-admin` requires, making the two layers one strongly-connected component in practice. It hurts most in three places: the WP_Scripts/WP_Styles/WP_Script_Modules triad kept in sync only by discipline, the internal-API↔REST-controller duplication, and testing (everything is an integration test riding a real database). Contribution flows through ~20 SVN committers; real authorship is in `Props` lines, and several critical areas have a bus factor of 1–2.

```mermaid
flowchart LR
    P[wp-content<br/>plugins & themes] -- "hooks API only<br/>(plugin.php, Ca=516)" --> I
    subgraph core [Every request loads ALL of this]
        I[wp-includes<br/>1,018 files · shared APIs<br/>hottest: script-loader, post, media]
        A[wp-admin<br/>243 files · admin screens<br/>CSS refresh 2026-Q1]
    end
    A -- "requires + API calls<br/>(sanctioned)" --> I
    I -. "44 hidden lazy requires<br/>(violation: Customizer, REST, updates)" .-> A
    E[Entrypoints: index.php · admin.php<br/>admin-ajax · wp-cron · REST hook] --> W[wp-settings.php<br/>~320 requires, the load-order spine] --> I
```

## 2. Territory

**Heavy responsibility (top of both churn and coupling rankings):**
- `wp-includes/` — 676 commits/yr; hottest files: `script-loader.php` (63), `post.php` (38), `default-filters.php` (38), `functions.php` (37), `media.php` (32).
- `wp-admin/includes` + `wp-admin/css` (216 + 124 commits) — an active, accessibility-driven admin UI refresh.
- `rest-api/endpoints` (84 commits) — the machine interface the block editor runs on.
- Bootstrap: `wp-settings.php` changed 30× — every new core file must be manually registered there.

**Deep vs shallow modules:** the API hubs are *deep and frozen* — `plugin.php` (hooks, used by 516 files, I≈0), `l10n.php` (504), `formatting.php` (375), `capabilities.php` (217), `class-wpdb.php` (effective reach ≈ whole codebase). Change-averse by design (3–8 commits/yr on the frozen ones). Shallow/unstable by design: `wp-settings.php` (I=0.99 — it *is* the dependency graph) and `wp-admin/includes/admin.php` (the admin's include manifest). Cleanest, most isolated code: `formatting.php` pure functions, `class-wp-error.php`, `class-wp-token-map.php`, `compat.php`.

**Activity over time:** ramp from 281 (2025-Q3) to a 611-commit peak in 2026-Q1 (admin refresh crest, wp-admin briefly outpaces tests), halving in 2026-Q2 when real-time collaboration was removed from core (2026-05-08). Test dirs mirror source ~1:1 — tests land in the same commit as the change, by convention.

## 3. Real connections

Sources: **[git]** = co-change from git history, **[req]** = require/import graph, **[both]** where they agree. Generated/vendored couplings are flagged — they're *cheap* (a build step maintains them), unlike hand-edited couplings.

| Coupling | Evidence | Source | Risk |
|---|---|---|---|
| `WP_Scripts` ↔ `WP_Styles` ↔ `WP_Script_Modules` | 13 & 7 co-commits; each one's tests change when the *sibling* changes | [git] | **Highest drift risk** — three parallel implementations of dependency resolution, consistency enforced only by reviewer discipline |
| Internal API ↔ REST controller (post/option/media ↔ `rest-api/`) | 5–9 co-commits per pair; 44 cross-area commits | [git] | High & asymmetric — controllers duplicate fields/sanitization/capability logic; divergence is invisible until a REST consumer (the block editor) hits it; capability divergence = security issue |
| New file → `wp-settings.php` + `default-filters.php` | 59 root↔includes co-commits; 9 for default-filters↔wp-settings | [both] | The "wiring tax": no autoloading, no self-registration. Fails loudly if forgotten — low risk, but mandatory |
| Option triple: `wp-admin/includes/schema.php` ↔ `option.php` ↔ `wp-admin/options.php` | 6 co-commits each | [git] | Fresh-install vs upgraded-site defaults can diverge |
| `wp-includes` → `wp-admin` inversions (Customizer, 10 REST controllers, update machinery, `connectors.php`/`view-config.php`) | 44 require edges across 28 files — all *conditional, inside function bodies* | [req] | Load-order tools miss them; admin code executes on frontend/cron/REST requests. `wp-admin/includes/{file,media,image,template,plugin}.php` are de-facto core libraries despite the path |
| Admin bootstrap knot | 6-file require cycle: `admin.php` ↔ `includes/admin.php` ↔ `includes/plugin.php` ↔ `admin-header.php` ↔ `includes/theme.php` ↔ `includes/upgrade.php`; plus Site Health pair | [req] | Cannot be loaded, tested, or reasoned about separately |
| Plugins → `pluggable.php` temporal cycle | Core loads plugins *first*, then `pluggable.php`, so plugins can redefine core auth/mail functions | [req, by design] | Core can't assume its own implementation runs |
| `assets/script-loader-packages.min.php` ↔ `script-modules-packages.min.php` (10), `wp-api-generated.js` (31 regens), PHPMailer trio (5) | co-commits | [git, **generated/vendored**] | Cheap coupling: maintained by Gutenberg package sync / fixture regen / upstream sync. **Never hand-edit** |

At layer granularity the two layers form **one strongly-connected component** — the cycle lives in the call graph, not the load graph, which is why static import tools under-report it.

## 4. Risk zones

1. **Asset-loading triad** (`class-wp-scripts/styles/script-modules.php`) — hottest subsystem + parallel copies + effectively one reviewer holding the line.
2. **REST controllers mirroring internal APIs** — duplicated capability/sanitization logic; drift is a functional bug at best, a security divergence at worst.
3. **Frozen hubs** (`plugin.php`, `class-wpdb.php`, `formatting.php`, `capabilities.php`) — an `esc_*`/`current_user_can` regression is an instant ecosystem-wide CVE; behavior is de-facto frozen public API.
4. **`wp-settings.php` load order** — hundreds of files implicitly assume the current order (pluggable after plugins, l10n first); reordering needs a full-boot smoke test of frontend/admin/ajax/cron/REST.
5. **The hidden `wp-includes → wp-admin` requires** — admin code on non-admin request paths (cron, REST, Customizer); still being introduced in new 7.1 code (`connectors.php`, `view-config.php`).
6. **HTML API** — increasingly the substrate other subsystems migrate onto (script/style tag output), with a bus factor of 2.

## 5. Who to ask

| Zone | Person(s) |
|---|---|
| Asset triad / script-loader | **Weston Ruter** (de-facto owner, 44/91 commits); Jon Surrell for tag-output |
| REST API | **Adam Silverstein** (media endpoints); **Timothy Jacobs** (schema/architecture review) |
| HTML API | **Jon Surrell** + **Dennis Snell** (own ~83% of commits) |
| theme.json / block-supports | **Isabel Brison**, **ramonopoly** (Gutenberg team — design questions go to the Gutenberg repo) |
| Admin UI / accessibility / CSS refresh | **Joe Dolson**; Jb Audras |
| Utility & formatting god-files | **Sergey Biryukov** (standards/docs); Dennis Snell (encoding correctness) |
| wpdb / PHPStan type conventions | **Weston Ruter** (campaign #64898); Sergey Biryukov (MySQL/MariaDB compat) |
| Bootstrap wiring | No single owner — churn is a side effect of feature work; apply the append-only rule |

Weston Ruter and Sergey Biryukov appear everywhere — treat them as fallbacks, not domain experts. The `Props` line (not git author) names who actually understands a change.

## 6. Day one — read in this order

1. `src/wp-settings.php` — the entire load order; the closest thing to an architecture document.
2. `src/wp-includes/plugin.php` — the hooks API; the extension mechanism *and* the router (ajax/REST dispatch is `do_action`).
3. `src/wp-includes/default-filters.php` — the hook wiring diagram: which core function fires on which hook.
4. `src/wp-admin/admin.php` → `src/wp-admin/includes/admin.php` — how every admin screen boots (and the 6-file cycle).
5. `src/wp-includes/script-loader.php` — hottest file in the repo; how every core script/style is registered.
6. `src/wp-includes/rest-api/endpoints/class-wp-rest-posts-controller.php` — the REST-mirrors-internal-API pattern in one file.
7. `src/wp-includes/html-api/class-wp-html-tag-processor.php` — the newest actively growing subsystem.
8. `tests/phpunit/includes/` + one mirror dir (e.g. `tests/phpunit/tests/dependencies/`) — the tests-with-source convention.

Dev-repo note: `src/index.php` is a build-reminder shim — run `npm run build` / `npm run dev` first. Verification floor for hub changes: `composer test` + `composer phpstan` (don't grow the baseline).

## 7. Limitations

- **12-month window only** (2025-07-05 → 2026-07-05). Older ownership and dormant-but-critical code (e.g. most of `pluggable.php`, XML-RPC) are invisible to churn metrics.
- **Method:** territory = filtered git co-change analysis (bulk commits >15 files, translations, generated assets, version bumps excluded); structure = require-graph parsing + call-site scans (import-based tools see almost nothing here — no namespaces); contributors = git author + `Props` line tallies.
- **SVN-mirror authorship caveat:** git author = one of ~20 SVN committers (all emails funnel through `@git.wordpress.org`); it measures who *lands* work, not who wrote it. Patch authorship lives in `Props` lines and has ±1–2 extraction noise.
- **What the map does NOT tell you:** runtime hook wiring done by plugins/themes (invisible to any static analysis), which couplings are intentional vs accidental (co-change is correlation), JS-side architecture (Gutenberg packages are synced in, developed in another repo), and anything about production performance or security posture.
- Conditional function-body requires mean coverage and static analysis both **under-report** coupling; when in doubt, grep `require.*wp-admin` in the file you're editing.
