# mrambow/.github

Zentrale GitHub-Defaults und sprachunabhängige Reusable Workflows für Repositories des Accounts `mrambow`.

## Inhalte

- [`.github/pull_request_template.md`](.github/pull_request_template.md) — Standard-PR-Template, das automatisch in allen Repositories ohne eigenes PR-Template greift.
- [`.github/workflows/reusable-gitleaks.yml`](.github/workflows/reusable-gitleaks.yml) — Wiederverwendbarer Secret- und Verbotspfad-Scan (`gitleaks` inkl. SHA256-Prüfung und `.env`/Key-Dateiprüfung).
- [`.github/workflows/reusable-dependabot-automerge.yml`](.github/workflows/reusable-dependabot-automerge.yml) — Wiederverwendbarer Squash-Auto-Merge für Dependabot Patch- und Minor-Updates (wartet über GitHub Auto-Merge auf alle Pflicht-Checks).
