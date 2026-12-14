# Pause automatic paper trading and reflection suggestions

Plan: [implementation](../implementation/2026-12-13-pause-automatic-trading-and-reflection.md)

Status: implementation complete; deployment verification pending.

- Set the default scheduled stock paper-order policy to false. The option policy remains false. The Raspberry Pi scheduler environment now explicitly sets both flags to false, and the running container has been recreated with both effective values false.
- Removed reflection and strategy evolution from the default scheduler job registry while keeping their manual entrypoints.
- Updated the deploy guide and scheduler registry test. `source ~/.venv/bin/activate && pytest tests/test_scheduler_jobs.py tests/trading/test_runtime_dispatch.py -q` passed (31 tests), and `git diff --check` passed.
- Verified Postgres reports `/var/lib/postgresql/data`, mounted from host path `/data/postgres_data` before deployment.
