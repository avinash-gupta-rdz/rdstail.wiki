# rdstail

**RDS logs straight from the RDS API to S3, Kafka, an HTTP webhook or
stdout. No CloudWatch Logs in the middle.** One static binary, one YAML
file, 85–95 % cheaper than the CloudWatch export path. Supports PostgreSQL,
MySQL and MariaDB on RDS, and Aurora PostgreSQL / MySQL instances.

```bash
brew install avinash-gupta-rdz/tap/rdstail
rdstail tail -i my-db --region us-east-1 --min-severity ERROR   # live errors, no config
```

## Find your path

| You want to… | Go to |
|---|---|
| Install it | [Installation](Installation) |
| See logs in 30 seconds, then ship them in 5 minutes | [Quick Start](Quick-Start) |
| Understand the config file | [Configuration](Configuration) |
| Run it for real: IAM, systemd, Docker, Kubernetes, upgrades | [Production Setup](Production-Setup) |
| Cover many databases, regions and accounts | [Scaling](Scaling) |
| Tune for busy databases and big fleets | [Performance and Throughput](Performance-and-Throughput) |
| Watch rdstail itself | [Monitoring](Monitoring) |
| Read, search and alert on the logs (no log platform needed) | [Recipes](Recipes) |
| Send logs to Datadog, Splunk, Loki, Elastic… | [Integrations](Integrations) |
| Get alerted on `DROP TABLE`, `GRANT`, failed logins | [Security Detections](Security-Detections) |
| Fix something | [Troubleshooting](Troubleshooting) · [FAQ](FAQ) |

## What do you already have?

| You have… | Start with | Time |
|---|---|---|
| Nothing, just a database to debug | `rdstail dump`, then [DuckDB](Recipe-DuckDB) on the dump file | 2 min |
| An S3 archive written by rdstail | [Athena](Recipe-Athena) or [DuckDB](Recipe-DuckDB) | 5 min |
| A spare VM / Docker host, want search + dashboards + alerts | [Loki + Grafana stack](Recipe-Loki-Grafana-Stack) | 10 min |
| Datadog, Splunk, Elastic, Loki, Axiom, Better Stack | [Integrations](Integrations) | 5 min |
| Audit / compliance requirements | [Audit logs → immutable S3](https://github.com/avinash-gupta-rdz/rdstail/blob/main/docs/compliance/audit-logs-immutable-s3.md) | 30 min |

## How it works

```
 RDS API (DescribeDBLogFiles / DownloadDBLogFilePortion)
    │
    ▼
 rdstail: poll → parse (timestamp, severity, multi-line) → batch
    │        checkpoint advances only after the sink durably ACKs
    ▼
 S3 · Kafka · HTTP · stdout ──▶ Athena / DuckDB / Loki / Datadog / your SIEM
```

- **At-least-once, never silently drops.** Checkpoints advance after a
  durable sink ACK; failed batches park in a dead-letter queue you can replay.
- **Handles RDS's quirks.** Hourly rotation, the 1 MB response cap, the
  MySQL error-log copy/truncate cycle, and reboots/failovers that lose
  the end of a file.
- **No database credentials and no network path to the DB.** It only uses
  the RDS control-plane API.

rdstail stays a shipper. It never runs queries, dashboards or alert rules
itself; the [recipes](Recipes) wire those up with tools you can swap out.

## Reference (in the repository)

[README](https://github.com/avinash-gupta-rdz/rdstail#readme) ·
[Full config reference](https://github.com/avinash-gupta-rdz/rdstail#full-config-reference) ·
[Commands](https://github.com/avinash-gupta-rdz/rdstail#commands) ·
[Architecture](https://github.com/avinash-gupta-rdz/rdstail/blob/main/docs/ARCHITECTURE.md) ·
[Changelog](https://github.com/avinash-gupta-rdz/rdstail/blob/main/CHANGELOG.md) ·
[Roadmap](https://github.com/avinash-gupta-rdz/rdstail/blob/main/ROADMAP.md) ·
[Releases](https://github.com/avinash-gupta-rdz/rdstail/releases)
