# cron-schedule-doctor

A zero-dependency CLI that audits cron schedules for risky frequency, missing timezone notes, DST surprises, overlapping jobs, dangerous commands, logging gaps, and production reliability.

```bash
npx cron-schedule-doctor crontab.txt --profile strict
npx cron-schedule-doctor crontab.txt --format markdown
```

## Why people use it

Cron jobs are quiet until they fail: jobs overlap, run in the wrong timezone, double-run during DST, hammer APIs every minute, hide errors, or execute dangerous shell commands. This tool gives maintainers a quick reliability and safety review before schedules go live.

## Checks

- Crontab is not empty and contains jobs.
- `CRON_TZ` or `TZ` is present.
- Strict mode recommends `MAILTO` or explicit alerting/logging.
- Very frequent jobs are flagged or rejected.
- Every-minute schedules are highlighted.
- Midnight jobs are nudged toward jitter/staggering.
- 02:00 jobs without timezone are warned for DST surprises.
- Identical schedules are flagged for thundering herd risk.
- `curl | bash` and `wget | sh` are rejected.
- `rm -rf /` is rejected.
- `sudo` is warned.
- Strict mode expects log redirection or `logger`.
- Frequent jobs should use `flock`, `run-one`, or another lock.
- Backup-looking jobs are reminded to verify offsite retention and restores.

## CLI

```text
cron-schedule-doctor <crontab> [options]
  --profile <basic|strict>
  --format <text|json|markdown>
  --fail-on-error
  --fail-on-warning
```

## CI example

```yaml
- run: npx cron-schedule-doctor deploy/crontab.txt --profile strict --fail-on-warning
```

## Good fit for

- Linux crontabs
- app scheduler templates
- ops runbooks
- backup jobs
- ETL/data sync jobs
- pull request checks for scheduled task changes
