# CLAUDE.md — sacda_modules (isle-modules)

SACDA's site module for Drupal 11, a git submodule of the `isle` repo at
`drupal/rootfs/var/www/drupal/web/modules/custom/sacda_modules`. The parent repo's
CLAUDE.md has the project-wide rules (config sync, deploys, never touch PROD).

## What it holds

| Feature | Where |
|---|---|
| **Hero sections** — `sacda_hero` config entities (path → title, subtitle, media UUID), `/admin/structure/sacda-hero` | `src/Entity/Hero.php`, `HeroResolver.php`, `sacda_modules.module` (preprocess_page) |
| Deploy hook `pin_hero_media` — recreates missing hero media from `image_fallback` with the UUID config expects | `sacda_modules.deploy.php` |
| **Place Lookup** — `/admin/content/places/lookup`, `/api/place-lookup`; local TGN + CGNDB table, never live Getty/NRCan calls | `src/PlaceLookup/`, `src/Drush/Commands/PlaceCommands.php` |
| **Term matches** for organise — `POST /api/organise/term-matches`, basic auth, `administer taxonomy`, read-only | `src/Controller/TermMatchController.php` |
| Collection thumbnail fallback (first child's image, stored) | `src/EventSubscriber/DiscoverFirstAvailableChildThumbnailSubscriber.php`, `src/ImageDiscovery/`, `ThumbnailCommands.php` |
| Year range facet widget | `src/Plugin/facets/widget/YearRangeWidget.php`, `js/year-range.js` |
| Front-page promoted exhibits (data for the theme) | `sacda_modules.module` |
| **Ingest audit** submodule — `/admin/content/ingest-audit`, Workbench CSV vs site by `field_identifier`, Svelte UI | `modules/sacda_ingest_audit/` |
| Legacy static-exhibit viewer `/exhibits/{node}` (Shadow DOM) | `src/Controller/ExhibitController.php`, `exhibits/`, `js/sacda-exhibit.js` — **dead code**, replaced by the embedded_exhibits module; remove it in a later change |

## Build

- Plain PHP; no build step for the module itself.
- Ingest audit UI: `cd modules/sacda_ingest_audit/ui && bun install && bun run build`.
  Its `dist/` **is committed** — rebuild and commit it with any `ui/src` change.
  `bun test` runs its tests.
- After changing routes, services or plugins: `drush cr`.

## Conventions

- Drush 13 commands live in `src/Drush/Commands/` with class names ending `Commands`.
- Anything that is content (hero media, nodes, terms) is not carried by `cim`; use a
  deploy hook (`*.deploy.php`, runs after `cim`) or a per-environment script.
- Schema changes go in `sacda_modules.install` (`hook_update_N`, runs before `cim`).
- The ingest audit's AI triage is token-based (`X-Triage-Token`); the token is set per
  environment in state. There is no LLM API key on the server.
- Work on a branch, merge to `main`, push, then bump the pointer in the parent repo.
  The parent's staging build takes this repo's `dev` branch, which must contain `main`.
- Never add AI attribution to commits.

## Gotchas

- The README's first section is about heroes only; the module grew from the former
  sacda_hero, sacda_exhibits and sacda_search modules.
- The term-matches endpoint replaced the short-lived `sacda_organise` module; keep its
  response shape stable, the organise preprocessor (workbench-preprocessor repo) relies on it.
- The `authority_resolver` dependency was dropped when that module was removed; don't
  re-add it.
