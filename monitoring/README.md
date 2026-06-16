# Monitoring

Python scripts that continuously log network health to CSV so intermittent,
time-dependent faults can be caught after the fact.

- `latency_logger.py` — pings gateway / DNS / external IP every minute, writes
  timestamp, latency, and packet loss to `latency_log.csv`.
- Put any raw captures under `raw/` (gitignored). Commit only aggregated CSV/graphs.

> Metadata only. Do not log or capture guest traffic contents.
