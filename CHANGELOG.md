# Changelog

All notable changes to `asignua/filament-group-summaries` are documented here.

## v1.3.1 - 2026-12-08

- Requires Filament ^5.12.1. Earlier 5.x releases are affected by Filament security advisories (published 2026-11-21 and 2026-11-28), and Composer now refuses to install them, so the lower bound is raised to the first patched release.
- The test suite also runs with immutable dates (extra CI step).

## v1.3.0 - 2026-11-24

- Requires Filament ^5.12 (was ^5.11.2): Filament 5.12 moved the table markup from `index.blade.php` into PHP concerns, so the internals test now targets that. Stay on v1.2.0 for Filament 5.11 and older.

## v1.2.0 - 2026-11-10

- Requires Filament ^5.11.2; replaced deprecated Filament API calls: none needed in code (phpstan deprecation scan clean; constraint raised from ^5.9).
- Laravel 13 deprecations: the workbench panel uses `PreventRequestForgery` (with a `VerifyCsrfToken` fallback for Laravel 12). Laravel 12 is still supported.

## v1.1.0 - 2026-11-01

- `SummaryGroup::position(SummaryPosition|Closure)`: `Bottom` (default, unchanged), `Top` (summary row under the group header, aligned under the table columns; the row after the records is hidden) or `Both`. Requested in filamentphp/filament#19615 (and #20227 for the table-level summary).
- `SummaryGroup::color(string|array|Closure|null)`: tints the group header with a Filament colour, by name, by group key / title map, or per group with a closure; light and dark mode (cf. filamentphp/filament#20228).
- New Alpine component `group-summaries-top` (loaded on demand) for the aligned row.
- `color()` also takes a shade map (`Color::Purple`, or a closure returning one); a map without the 400/500 shades is ignored instead of failing. The tint no longer widens the table wrapper (no sideways scroll).
- The top row hides the cell of a responsively hidden column and aligns every group in a table with one observer pair.
- Workbench: demo page `/admin/orders` and a seeder; art for the new options.

## v1.0.2 - 2026-10-25

- Screenshots and the cover carry the «made in asign» mark; README shows the Stand With Ukraine badge.
- Dependency updates (CI actions, dev tooling).

## v1.0.1 - 2026-10-08

- Header summarizers render through `toHtml()` (like the footer), so a custom `->view()` and published view overrides show in the group header; `Values` with a custom view is no longer flattened.
- `<pre>`, `<blockquote>`, `<figure>`, `<nav>` and the other tags that implicitly close a `<p>` are flattened to `<span>` in the header strip; `<hr>` is dropped.
- Docs: `hideTrailingSummary()` needs the stylesheet, which outside a panel must be linked by hand.

## v1.0.0 - 2026-10-05

- `SummaryGroup` (a `Group` subclass): `summariesInHeader()`, `summaryColumns()`, `columnLabels()`, `hideTrailingSummary()`, `defaultDirection()`, `makeDefaultOn()`.
- Livewire hook that applies a group's default direction when the group is picked in the grouping dropdown.
- `GroupSummariesPlugin` links the stylesheet after the panel theme.
- Laravel Boost guidelines for coding agents.
