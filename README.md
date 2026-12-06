# Cloud maintenance executor

This repository contains only a GitHub Actions workflow for an owner's private
market-data application. It uses standard GitHub-hosted Linux runners.

The application source, SQLite databases, raw source records and backups remain
in a separate private repository. They are fetched into the temporary runner,
never committed here, and never uploaded as public artifacts. Credentials use
GitHub Actions secrets. Only owner-authorized dispatches and the nightly schedule
run this workflow; pull requests cannot run it.

Data providers' rate limits, GitHub platform usage policies and hosting quotas
still apply. There is no promise of unlimited resources.

Daily operational status is recorded in `executor-health.json`. It reports a real
workflow result and link, without private source code, database data or secrets.
Historical repair progress is published at
https://taiwan-market-lab.pages.dev/backfill.html.
