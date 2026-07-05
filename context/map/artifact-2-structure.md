# WordPress Core — Structural Analysis (Layers, Hubs, Cycles, Risks)

> Scope: `src/` of wordpress-develop (trunk, 7.1-alpha). Data computed from the actual
> `require`/`include` graph across 1,275 PHP files (wp-includes: 1,018 · wp-admin: 243 ·
> root entrypoints: 14) plus call-site scans for global-function APIs. Re-verified 2026-07-05.
> Key metric definitions: **Ca** = afferent coupling (files that depend on it),
> **Ce** = efferent coupling (files it depends on), **I** = instability = Ce/(Ca+Ce)
> (0 = stable/safe to depend on, dangerous to change; 1 = unstable/depends on everything).

## Reading guide for agents

- WordPress core has **no autoloader and no namespaces**. Dependency edges are
  `require` statements + calls to **global functions/classes**. Import-based tools
  (deptrac, use-statement analysis) see almost nothing; require-parsing + PHPStan
  call-path analysis is what works here.
- All state is global: `$wpdb`, `$wp_query`, `$wp_filter`, `$current_user`, plus
  hundreds of constants (`ABSPATH`, `WPINC`, `WP_CONTENT_DIR`).
- Every request loads the **entire** core (`wp-settings.php`, ~320 requires) before
  any routing happens. There is no lazy core; layering discipline exists only above
  that baseline.

---

## 1. Layer Boundaries & Violations

### Sanctioned dependency direction

```
wp-content (plugins/themes)  ──hooks/API──▶  wp-includes  ◀──requires──  wp-admin
```

- **wp-admin → wp-includes**: allowed and pervasive (17 direct require edges + all
  global API calls). wp-admin is a consumer layer.
- **wp-content → core**: clean by construction. Core never requires plugin/theme
  files by name — only `wp_get_active_and_valid_plugins()` loops and
  `wp-includes/template-loader.php`. wp-content reaches back exclusively through the
  hooks API (`wp-includes/plugin.php`) and pluggable function overrides
  (`wp-includes/pluggable.php`, loaded late so plugins can redefine its functions).
- **wp-includes → wp-admin**: FORBIDDEN in principle, but **44 require edges exist**
  across **28 wp-includes files**. These are the layer violations.

### Inverted dependencies (wp-includes → wp-admin), by cluster

| Cluster | Representative files | Pulls from wp-admin | Severity |
|---|---|---|---|
| **Customizer** | `wp-includes/class-wp-customize-manager.php` (requires `update.php`, `file.php`, `media.php`, `image.php`, `theme.php`), `class-wp-customize-nav-menus.php`, `class-wp-customize-widgets.php`, 3 files in `wp-includes/customize/` | admin template/media/widget helpers | **High** — admin UI shipped in the core layer; largest structural inversion |
| **REST API controllers** | 10 controllers in `wp-includes/rest-api/endpoints/` (attachments, plugins, users, templates, site-health, autosaves, block-directory, font-faces, posts, widgets) | `wp-admin/includes/{image,media,plugin,user}.php`, `class-wp-site-health.php` | **High & growing** — admin operations exposed on frontend request paths |
| **Update/install machinery** | `wp-includes/update.php`, `class-wp-plugin-dependencies.php`, `class-wp-recovery-mode-email-service.php`, `ms-site.php` | `class-wp-upgrader.php`, `plugin.php`, `upgrade.php` | Medium — admin work executed on cron/recovery (non-admin) requests |
| **Core API hubs (one-off lazy requires)** | `wp-includes/theme.php`, `l10n.php`, `functions.php`, `script-loader.php`, `class-wp-editor.php` | mostly `wp-admin/includes/file.php`, `translation-install.php` | Medium — these files are themselves top hubs, so the inversion is reachable from nearly anywhere |
| **New 7.1 APIs** | `wp-includes/connectors.php` (Connectors API), `wp-includes/view-config.php` (entity view config API) | `wp-admin/includes/plugin.php` (lazy `require_once` in function bodies) | Low today, but shows the inversion pattern is still being introduced in new code |

**Critical property:** every one of these inversions is a **runtime-conditional
`require_once` inside a function body**, never a top-of-file load. Load-order
analysis will not catch them; only call-path analysis (PHPStan custom rule) will.

**De-facto misplaced shared libraries:** `wp-admin/includes/{file,media,image,template,plugin}.php`
are required so often from wp-includes that they behave as core libraries that
happen to live in the admin layer. Treat them as core when assessing blast radius.

**Annotation debt:** ~2/3 of raw "wp-admin" mentions in wp-includes are
`/** This filter is documented in wp-admin/... */` doc cross-references, not code
coupling. `wp-includes/blocks/latest-comments.php` explicitly *copied* code from
`wp-admin/includes/template.php` to avoid an include — duplication used as a
boundary workaround.

---

## 2. Central Hubs & Core Entrypoints

### API hubs (coupling = call-site usage; no require needed once wp-settings.php ran)

| File | Role | Ca (files using it) | I | Notes |
|---|---|---|---|---|
| `wp-includes/plugin.php` | Hooks API (`add_action`, `apply_filters`, …) | **516** (356 inc / 150 adm / 10 root) | ≈0.00 | Most load-bearing file in the codebase AND the extension seam for all of wp-content |
| `wp-includes/l10n.php` | Translation (`__()`, `_e()`) | 504 | ≈0.00 | |
| `wp-includes/formatting.php` | Escaping/sanitizing (`esc_*`, `sanitize_*`) | 375 | ≈0.02 | |
| `wp-includes/functions.php` | Utility grab-bag (`wp_die`, `wp_parse_args`) | 279+ | 0.05 | Classic god-file; also has 5 direct requires |
| `wp-includes/capabilities.php` | `current_user_can` | 217 | ≈0.02 | Used by MORE admin files (121) than includes files (96) — the admin's true backbone |
| `wp-includes/option.php` | Options API | 183 | ≈0.02 | |
| `wp-includes/class-wp-error.php` | Error value type | 167 | 0.00 | |
| `wp-includes/class-wpdb.php` | `$wpdb` DB layer | 96 direct | ≈0.02 | Options/posts/meta/terms all sit on it → effective Ca ≈ entire codebase |

### Require-level hubs

| File | Role | Ca | Ce | I | Notes |
|---|---|---|---|---|---|
| `wp-settings.php` | Composition root: defines the entire core load order | 1 | **~320** | **0.99** | Maximally unstable by design — it IS the dependency graph |
| `wp-admin/admin-footer.php` | Admin page footer | 73 | 0 | 0.00 | Required by every admin screen |
| `wp-admin/admin-header.php` | Admin page header | 69 | 3 | 0.04 | |
| `wp-admin/admin.php` | Admin bootstrap | 67 | 8 | 0.11 | Every wp-admin screen starts here |
| `wp-includes/version.php` | Version constants | 12 | 0 | 0.00 | Most stable file in the repo |
| `wp-admin/includes/file.php` | Filesystem API | 11 | 3 | 0.21 | Frequently lazy-required FROM wp-includes |
| `wp-load.php` | Config finder + boot trigger | 10 | 5 | 0.33 | Funnel for all entrypoints |
| `wp-admin/includes/plugin.php` | Plugin management | 10 | 3 | 0.23 | |
| `wp-admin/includes/admin.php` | Manifest of all admin includes | 7 | **31** | 0.82 | wp-admin's analogue of wp-settings.php |
| `wp-includes/pluggable.php` | Overridable auth/mail functions | 5 | 6 | 0.55 | Deliberately loaded AFTER plugins so they can redefine its functions |

### Entrypoints and request flow

| Entrypoint | Role | Flow |
|---|---|---|
| `index.php` → `wp-blog-header.php` | Frontend | → `wp-load.php` → `wp-config.php` → **`wp-settings.php`** (full core) → `wp()` main query → `wp-includes/template-loader.php` → active theme |
| `wp-load.php` | Shared boot shim (Ca=10) | Locates `wp-config.php` (walks up one dir if needed) → wp-settings.php |
| `wp-admin/admin.php` | All admin screens | wp-load → auth redirect → `wp-admin/includes/admin.php` (31 includes) → `menu.php` → specific screen → `admin-header.php` … `admin-footer.php` |
| `wp-admin/admin-ajax.php` | AJAX for front AND back office | wp-load → `includes/admin.php` → `ajax-actions.php` → dispatch via `do_action("wp_ajax_{$action}")` — **the hook system is the router** |
| `wp-admin/admin-post.php` | Generic form handler | Same pattern, `admin_post_{$action}` hooks |
| `wp-cron.php` | Pseudo-cron | wp-load → due events; where the update-machinery layer inversions actually execute |
| `wp-login.php` | Auth | wp-load + `class-phpass.php` |
| `xmlrpc.php` | Legacy RPC | wp-load + **`wp-admin/includes/admin.php`** — structurally straddles both layers |
| REST API | Modern API | No dedicated file: routed via `rest_api_loaded` hook on `parse_request` — inherits the frontend boot path, then lazy-requires wp-admin per §1 |

Note (dev repo only): `src/index.php` is a build-reminder shim; the real entry is
`src/_index.php`. Run `npm run build`/`npm run dev` first.

---

## 3. Circular Dependencies (Cycles)

Tarjan SCC over the require graph found **2 file-level cycles**, both inside wp-admin:

1. **The admin bootstrap knot (6 files):**
   `wp-admin/admin.php ↔ wp-admin/includes/admin.php ↔ wp-admin/includes/plugin.php ↔
   wp-admin/admin-header.php ↔ wp-admin/includes/theme.php ↔ wp-admin/includes/upgrade.php`
   — the admin bootstrap, its include-manifest, and its header mutually require each
   other (all `require_once`, conditional). Any change to one of these six files is a
   change to all of them: they cannot be loaded, reasoned about, or tested separately.
2. **Site Health pair:** `wp-admin/site-health-info.php ↔ wp-admin/includes/class-wp-site-health.php`.

**The bigger cycle is at layer granularity:** wp-includes → wp-admin (44 edges, §1)
plus wp-admin → wp-includes (17 require edges + all API usage) means **the two layers
form one strongly-connected component**. There is no order in which one layer can be
understood/loaded/tested without the other once Customizer, REST, or upgrade paths are
involved. File-level cycles are rare only because inversions are hidden inside
conditional function-body requires — the cycle exists at call-graph level, not
load-graph level.

There is also an intentional **temporal cycle**: core loads plugins (wp-content),
*then* loads `wp-includes/pluggable.php`, allowing plugins to preempt core function
definitions. Core's own auth/mail behavior therefore depends on what wp-content chose
to define — an inversion by design, invisible to any static require graph.

---

## 4. Testing Risks & Isolation Barriers

| Barrier | Details | Impact on testing |
|---|---|---|
| **`$wpdb` global** | 96 files reference it directly; options/meta/posts/terms/users APIs all funnel into it | Nothing that touches persisted state can be unit-tested without a real MySQL/MariaDB (core's own test suite bootstraps a full DB and wraps tests in transactions). No repository seam exists to mock |
| **`$wp_filter` hook state** | 516 files fire or register hooks; behavior of any function can be mutated by any previously-registered hook | Tests are order-sensitive and cross-contaminating unless hook state is reset per test (the core suite does this in `WP_UnitTestCase`) |
| **Full-boot requirement** | `wp-settings.php` loads ~320 files unconditionally; most functions assume constants (`ABSPATH`, `WPINC`), loaded translations, and initialized globals | There is effectively **no isolated unit testing of core files** — every test is an integration test riding the core bootstrap |
| **Pluggable functions** | `wp_mail()`, `wp_check_password()`, `wp_verify_nonce()` etc. are `function_exists()`-guarded | Once defined, cannot be redefined within a PHP process — mocking requires pre-loading a stub before bootstrap, or filters where offered |
| **Conditional admin requires** | The 44 wp-includes → wp-admin lazy requires mean code paths change shape depending on which functions ran first in the process | Coverage and static analysis both under-report; a test that hits Customizer/REST/upgrade paths silently drags the admin layer into scope |
| **Inner functions** | `wp-admin/includes/export.php` (13×), `file.php`, `wp-includes/canonical.php` define functions inside functions | Already ignored in `phpstan.neon.dist`; untestable and invisible to PHPStan |
| **Hardest-to-isolate zones** | Customizer classes, REST controllers with admin deps, `class-wp-upgrader.php` graph (Ce=18), anything in the §3 admin-bootstrap cycle | Highest coupling × conditional loading × global state — expect the worst test ROI here |

**Cleanest testable code:** pure-function files with I≈0 and no DB access —
`formatting.php` (most of it), `class-wp-error.php`, `class-wp-token-map.php`,
`compat.php`. Start isolation efforts there.

---

## 5. Architectural Warnings (Blast Radius per Hub)

| If you modify… | Blast radius | Rules of engagement |
|---|---|---|
| `wp-includes/plugin.php` | **Everything** — 516 core files + every plugin/theme in existence. Hook semantics (priority ordering, `$wp_filter` structure, iteration-during-dispatch) are de-facto frozen public API | Behavior changes are effectively prohibited. Additive changes only; run the full suite AND assume ecosystem breakage for any semantic change |
| `wp-settings.php` | Every request. Reordering requires changes what's defined when; hundreds of files implicitly assume the current order (e.g. `pluggable.php` after plugins, l10n before anything translating) | Treat the file as an ordered manifest: append-only where possible; any reorder needs a full-boot smoke test of frontend, admin, ajax, cron, REST |
| `wp-includes/class-wpdb.php` | All persisted state, all data APIs, plus thousands of plugins calling `$wpdb` directly (`prepare()`, `get_results()`, table-name properties are public API) | Method signatures and public properties are frozen. Schema/escaping changes need the full DB test suite |
| `wp-includes/functions.php`, `formatting.php`, `l10n.php`, `capabilities.php`, `option.php` | 180–500 core files each; escaping/caps changes are **security-sensitive** (an `esc_*` or `current_user_can` regression is an instant CVE across the ecosystem) | Never change return types or falsy-value semantics; add new functions instead of altering old ones |
| `wp-admin/includes/{file,media,image,template,plugin}.php` | **Not admin-local** despite the path — Customizer, REST controllers, cron upgrades, and frontend media paths all lazy-require them (§1) | Test frontend + REST + cron paths, not just wp-admin screens, for any change here |
| `wp-admin/admin.php` / `includes/admin.php` / `admin-header.php` | All 67–73 admin screens at once, and each other (6-file cycle, §3) | Changes to any file in the cycle require re-testing the whole admin bootstrap; don't assume you can touch one in isolation |
| `wp-includes/pluggable.php` | Every function here may already be overridden by a plugin — core cannot assume its own implementation runs | Never add a hard dependency on internal behavior of a pluggable function; change via new filters, not new logic inside |
| `wp-includes/version.php` | Trivial content, but `$wp_db_version` bumps trigger site-wide DB upgrade routines on every install | Only bump `$wp_db_version` together with a matching `wp-admin/includes/upgrade.php` migration |

### Standing guidance for agents working in this repo

1. **Direction rule:** new code in `wp-includes` must not reference `wp-admin`
   symbols or paths — if admin functionality is needed, that's the signal the helper
   belongs in wp-includes. Existing violations (§1) are legacy, not precedent.
2. **Extension rule:** interact with wp-content only through hooks
   (`do_action`/`apply_filters`) and template loading — never by path.
3. **Verification floor:** any change touching a §2 hub needs the PHPUnit suite
   (`composer test`) + PHPStan (`composer phpstan`, level 0 with baseline —
   don't grow the baseline) at minimum.
4. **Beware conditional requires:** grep for `require.*wp-admin` inside the file
   you're editing before assuming it's admin-independent.
