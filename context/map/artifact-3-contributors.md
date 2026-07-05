# Contributors Map — wordpress-develop (Who Knows What)

Window: 2025-07-05 → 2026-07-05 (same 12-month window as artifacts 1 and 2).
Areas analyzed: the hubs from artifact 2 (structure) crossed with the hotspots from
artifact 1 (territory).

## 1. Methodology & the Committer/Props Model

WordPress core uses an SVN gatekeeper model that any contributor analysis must
account for:

- **Git author = core committer** (~20 people with commit access). Committer counts
  measure *who reviews, lands, and is accountable for* changes in an area.
- **Actual contributors are credited in `Props <names>.` lines** in commit bodies.
  Props counts measure *who writes patches and participates* in an area.
- Both signals were computed per area. Where a name dominates both columns
  (e.g. Weston Ruter / `westonruter`), that person both writes and lands the work —
  the strongest ownership signal.
- High-props/zero-commit names (`mukesh27`, `sabernhardt`, `huzaifaalmesbah`,
  `shailu25`) are prolific patch/review contributors without commit access; they
  appear across all areas and are *breadth* signals, not area-ownership signals.

## 2. Repo-Wide Picture (src/, 1,368 commits)

| Committer | Commits | Profile |
|---|---|---|
| Sergey Biryukov | 295 | Maintenance backbone: coding standards, docs corrections, code modernization, small correctness fixes across every subsystem |
| Weston Ruter | 233 | The period's defining campaign: PHPStan integration + type-safety sweep (#64898), plus performance work; touches every hub including the frozen ones |
| Joe Dolson | 132 | Admin UI & accessibility (the admin CSS refresh from artifact 1) |
| Dennis Snell | 67 | HTML API co-author |
| Ella Van Durpe | 66 | Gutenberg→core PHP merges; real-time collaboration (added, made opt-in, then removed within the window) |
| Jb Audras | 59 | Admin & general maintenance |
| Jon Surrell | 51 | HTML API owner; drives HTML API adoption into other subsystems |
| Aki Hamano | 48 | Blocks/editor maintenance |

Top props (patch authors): `westonruter` 373, `mukesh27` 254, `sabernhardt` 198,
`SergeyBiryukov` 162, `joedolson` 161, `wildworks` 135, `audrasjb` 134.

## 3. Ownership by Area

### Asset/dependency system — script-loader.php, WP_Scripts/Styles/Modules (91 commits; artifact 1's #1 hotspot, coupling group A)

| Person | Signal | Focus |
|---|---|---|
| **Weston Ruter** | 44/91 commits, 55 props | De-facto owner. Script modules i18n, on-demand block styles for classic themes via output buffering, stylesheet ordering/cascade preservation, defer/footer semantics |
| **Jon Surrell** | 14 commits, 26 props | Modernization through the HTML API: SCRIPT/style tag generation via HTML API, removal of non-HTML5 script support and CDATA wrappers, deprecating `wp_sanitize_script_attributes()` |
| Peter Wilson | 18 props | Regular reviewer/patcher |
| Jonathan Desrosiers, Riad Benguella | 5 commits each | Gutenberg package-sync side |

**Who to ask before touching WP_Scripts/WP_Styles/WP_Script_Modules drift (group A risk): Weston Ruter first, Jon Surrell for anything tag-output related.**

### Hooks core — plugin.php, class-wp-hook.php (5 commits; frozen API)

| Person | Signal | Focus |
|---|---|---|
| **Weston Ruter** | 3 commits | `spl_object_id()` hook-ID performance change, `$priority` param parity for `has_filter()`/`has_action()`, callback type-safety |
| Greg Ziółkowski | 1 commit | Abilities API lifecycle filters + `WP_Filter_Sentinel` (the only new hook-system primitive in the window) |
| Pascal Birchler (swissspidy) | 1 commit, 4 props | API-parity work |

### Database layer — class-wpdb.php (8 commits; frozen API)

| Person | Signal | Focus |
|---|---|---|
| **Weston Ruter** | 4 commits, 3 props | PHPStan conditional return types on `get_results()`/`get_row()`/`get_col()`/`get_var()` (eliminated 400+ PHPStan errors), `void`→proper return types, PHP 8.5 null-offset fixes |
| **Sergey Biryukov** | 4 commits, 2 props | MariaDB version-detection edge cases in `has_cap()`, `SET STATEMENT` support in `get_table_from_query()`, docs/standards |
| Christoph Daum (apermo) | 2 props | Weston's main collaborator on the wpdb type-safety PRs |

No security patches or abstraction changes landed; all work was type/docs/compat.

### REST API — rest-api/ (102 commits)

| Person | Signal | Focus |
|---|---|---|
| **Adam Silverstein** | 19 commits, 18 props | Media-facing endpoints: attachment encode quality, sideload validation, client-side media processing |
| Sergey Biryukov | 16 commits | Docs/standards maintenance |
| Ella Van Durpe | 12 commits, 10 props (ellatrix) | Collaboration/Notes endpoints (Gutenberg merges) |
| Greg Ziółkowski | 9 commits, 12 props | Abilities API REST controllers |
| Timothy Jacobs | 9 props | Long-standing REST API component maintainer — still the schema/architecture reviewer |

### HTML API — html-api/ (42 commits; strongest ownership concentration in core)

| Person | Signal | Focus |
|---|---|---|
| **Jon Surrell** | 28/42 commits, 33 props | Parser correctness: decoder match lengths, self-closing flag edge cases, namespace-aware element lookup, API surface discipline (`step()` discouraged) |
| **Dennis Snell** | 7 commits, 29 props | Co-author/design partner on nearly everything (props on 29 of 42) |

**Bus factor 2.** Effectively all HTML API knowledge lives with these two people.

### Global styles / block themes — theme-json, block-supports (69 commits)

| Person | Signal | Focus |
|---|---|---|
| **Isabel Brison** | 16 commits, 23 props | Global styles feature selectors, grid layout, viewport/state styles (responsive editor work) |
| Weston Ruter | 15 commits | Hardening & performance of block-level CSS rendering; type safety |
| **ramonopoly** | 10 commits, 24 props | theme.json engine — top props contributor in the area |
| andrewserong, aaronrobertshaw | 14 + 11 props | Gutenberg-side collaborators |

This area is staffed by the Gutenberg team; design questions route to the
Gutenberg repo, not core Trac.

### Utility god-files — functions.php, formatting.php (64 commits)

| Person | Signal | Focus |
|---|---|---|
| **Sergey Biryukov** | 17 commits | Standards, docs, modernization (`array_any()` adoption) |
| **Weston Ruter** | 16 commits, 28 props | Type safety, PHPStan compliance |
| Dennis Snell | 11 commits, 15 props | Formatting/encoding correctness (his HTML/text-encoding expertise applied to `formatting.php`) |

Artifact 2 flags these as security-sensitive (esc_*/sanitize_* regressions = CVE);
the people above are the review path.

### Bootstrap & hook wiring — wp-settings.php, default-filters.php (57 commits)

| Person | Signal | Focus |
|---|---|---|
| **Ella Van Durpe** | 8 commits, 9 props | Feature registration churn: real-time collaboration added → opt-in → removed; Notes; Gutenberg PHP merges |
| **Weston Ruter** | 7 commits, 20 props | Template-enhancement output buffering (new `wp_finalized_template_enhancement_output_buffer` action), hook-timing moves |
| Dennis Snell, Adam Silverstein, Greg Ziółkowski | 4–5 each | Each new subsystem (HTML API, media, Abilities) must register here — the "wiring tax" from artifact 1, coupling group C |

Churn here is a *side effect* of feature work elsewhere; there is no single owner
of load order itself. Treat reorderings with the artifact-2 rules (append-only,
full-boot smoke test).

### Admin — wp-admin/ incl. CSS refresh (391 commits)

| Person | Signal | Focus |
|---|---|---|
| **Sergey Biryukov** | 105 commits | Maintenance across all admin screens |
| **Joe Dolson** | 79 commits, 101 props | The admin UI refresh from artifact 1: spacing/alignment, links, cursor/focus states — accessibility-driven |
| Weston Ruter | 64 commits, 89 props | Cross-cutting type safety + escaping |
| Jb Audras | 34 commits, 66 props | Admin maintenance |
| huzaifaalmesbah, sabernhardt, shailu25, noruzzaman | 48–74 props each | The volunteer patch cohort concentrates here (CSS/UI patches) |

### Media — media.php, image editors (36 commits)

| Person | Signal | Focus |
|---|---|---|
| **Adam Silverstein** | 12 commits, 8 props | Client-side media processing (introduced, reverted, re-introduced within the window — feature in flux), crossorigin/DIP policy |
| **Weston Ruter** | 10 commits, 17 props | URL escaping consistency, `fetchpriority` optimization, guarding false returns |

## 4. Knowledge Concentration & Bus-Factor Risks

| Area | Concentration | Risk note |
|---|---|---|
| HTML API | **2 people** (Surrell + Snell own ~83% of commits and appear in props of nearly every change) | Highest bus-factor risk in core; also the dependency other subsystems are being migrated *onto* (script tags, style tags) |
| Asset/dependency system | Weston Ruter ≈ 48% of commits | The #1 churn hotspot (artifact 1) has effectively one primary owner; group-A drift discipline currently = one person's review attention |
| PHPStan/type-safety campaign | Weston Ruter (repo-wide, #64898) | A single-driver initiative touching every frozen hub; if it stalls, half-annotated APIs remain |
| theme.json / block-supports | Gutenberg team (Brison, ramonopoly, Serong, Robertshaw) | Knowledge lives partly outside this repo's contributor pool |
| Frozen hubs (plugin.php, class-wpdb.php) | Nobody "owns" them day-to-day | By design: 3–8 commits/year, additive only. Ownership = the review gauntlet, not a person |
| Admin UI refresh | Joe Dolson + volunteer cohort | Broad and healthy; lowest concentration risk |

## 5. Standing Guidance for Agents

- **Route by area, not by name recognition.** Weston Ruter and Sergey Biryukov
  appear everywhere; that makes them fallbacks, not necessarily the domain expert.
  Domain experts: Surrell/Snell (HTML API, tag output anywhere), Silverstein
  (media + media REST), Brison/ramonopoly (theme.json), Dolson (admin UI/a11y),
  Ziółkowski (Abilities API), Jacobs (REST architecture).
- **Anything touching WP_Scripts/WP_Styles/WP_Script_Modules** (coupling group A):
  expect review from Weston Ruter; check whether the same change is needed in the
  sibling classes before submitting.
- **PHPDoc/type changes to core hubs** are not cosmetic here — they are part of an
  active PHPStan campaign (#64898) with established conventions
  (`@phpstan-return` conditional types). Match the existing pattern from recent
  wpdb/plugin.php commits rather than inventing annotations.
- **Props etiquette:** patches from non-committers land via a committer with Props
  credit. When git-blaming for context, the author field tells you the committer;
  read the Props line to find who actually understands the change.
