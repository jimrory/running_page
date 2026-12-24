# Upstream Sync Ledger

Tracks synchronization from upstream [`yihong0618/running_page`](https://github.com/yihong0618/running_page) into `jimrory/running_page`.

- **Current upstream baseline**: `5108667` (2026-12-22)
- **Safety rules & baseline reference**: see `docs/upgrade-2026-10.md`.

## Sync History

| Date | Upstream Baseline | Applied | Skipped | Notes |
|---|---|---|---|---|
| 2026-10-28 | `3bec720` (2026-10-26) | Running Page 3.0 upgrade (PR #1) | — | Initial 3.0 upgrade by Codex; see `docs/upgrade-2026-10.md` |
| 2026-11-21 | `1730095` (2026-11-19) | `#1161` (`cc1e3b1`), `#1162` (`7b27fa3`), `#1167` (`15c553e`, `be82382`) | `#1163` (`06afe09`, `df43d9e`) | Python-only fixes (extension-only GPX, `default_timezone()`, Ruff cleanup); skipped unrelated runner domain update |
| 2026-11-29 | `f355793` (2026-11-25) | — | `#1166` (`f31cf72`), `#1168` (`f355793`) | Evaluated and skipped Health Auto Export + Google Drive sync additions (using Strava sync only) |
| 2026-12-12 | `5553ba7` (2026-12-11) | `#1172` (`f3fcc30`), `#1173` (`f715594`, `6834d0a`), `#1098` (`c5e7129`) | `#1170` (`bc125e5`), `#1171` (`3aab0f0`) | Fixed ChinaMap province count (34) & dashboard selection/focus outlines; bumped actions/setup-python to v6; skipped GitHub Pages & Keep fixes |
| 2026-12-24 | `5108667` (2026-12-22) | `#1178` (`ae465bf`), `#1180` (`5108667`) | `167212a`, `#1175` (`2a31171`), `#1177` (`50ad8cc`) | Synced dual-theme switcher, build/runtime perf refactor, native MapLibre + CARTO brand map styles, Classic CityTour & year-scoped city anchors; preserved all personal data, metadata, footer, and config |
