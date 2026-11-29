# mrambow/.github

Zentrale GitHub-Defaults, Composite Actions und sprachunabhängige Reusable Workflows für Repositories des Accounts `mrambow`.

## Inhalte

- [`.github/pull_request_template.md`](.github/pull_request_template.md) — Standard-PR-Template, das automatisch in allen Repositories ohne eigenes PR-Template greift.
- [`actions/gitleaks/action.yml`](actions/gitleaks/action.yml) — Bevorzugte Composite Action für Secret- und Verbotspfad-Scans (`gitleaks` inkl. SHA256-Prüfung und `.env`/Key-Dateiprüfung) ohne zusätzliche Runner-VM (`uses: mrambow/.github/actions/gitleaks@<40-hex-sha>` nach `actions/checkout` mit `fetch-depth: 0`).
- [`.github/workflows/reusable-gitleaks.yml`](.github/workflows/reusable-gitleaks.yml) — Wiederverwendbarer Workflow-Wrapper für Gitleaks (Legacy/Standalone-Job).
- [`.github/workflows/reusable-dependabot-automerge.yml`](.github/workflows/reusable-dependabot-automerge.yml) — Wiederverwendbarer Squash-Auto-Merge für Dependabot Patch- und Minor-Updates (wartet über GitHub Auto-Merge auf alle Pflicht-Checks).
