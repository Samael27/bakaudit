# bakaudit

Backup Health Auditor for self-hosted infrastructure. Discovers databases in Docker, checks backup freshness, performs automated backups, and reports overall backup health.

**Zero dependencies** — just bash + docker + coreutils.

## Why?

If you're self-hosting with Docker (Coolify, Portainer, etc.), you probably have multiple PostgreSQL, MySQL, and Redis instances running. But do you have backups? Are they recent? Are they valid? `bakaudit` answers all of that in one command.

## Quick Start

```bash
# Clone
git clone https://github.com/Samael27/bakaudit.git
cd bakaudit

# Make executable
chmod +x bakaudit

# Run audit
./bakaudit

# Create backups for all discovered databases
./bakaudit backup

# Set up daily automated backups
./bakaudit schedule daily
```

## Commands

| Command | Description |
|---------|-------------|
| `bakaudit` / `bakaudit audit` | Full backup health audit with scoring (default) |
| `bakaudit backup [target]` | Backup all databases (or a specific container) |
| `bakaudit list` | List existing backups with age and size |
| `bakaudit volumes` | Show Docker volume sizes (sorted, categorized) |
| `bakaudit cleanup` | Remove backups older than retention period |
| `bakaudit restore <file> <container>` | Restore a backup to a container |
| `bakaudit schedule [freq]` | Set up cron job (daily/weekly/hourly) |
| `bakaudit help` | Show usage |

## Features

- **Auto-discovery** — Finds all PostgreSQL, MySQL, Redis, and MongoDB containers in Docker
- **Backup execution** — `pg_dump`, `mysqldump`, `redis-cli BGSAVE` with gzip compression
- **Health scoring** — 0-100 score per database based on backup age, size, redundancy
- **Grades** — A/B/C/D/F overall infrastructure backup health
- **Volume analysis** — Docker volume sizes sorted by size, categorized by type
- **Retention management** — Automatic cleanup of old backups
- **Restore helper** — Guided restore from backup files back into containers
- **Cron scheduling** — One-command setup for automated daily backups
- **3 output formats** — Terminal (colored), Markdown, JSON
- **Dry-run mode** — Preview all operations before executing

## Options

```
-f, --format <fmt>      Output format: terminal, markdown, json
-d, --dir <path>        Backup directory (default: /home/devuser/backups)
-a, --max-age <hours>   Max acceptable backup age (default: 168 = 7 days)
-r, --retention <days>  Retention period (default: 30 days)
-n, --dry-run           Show what would be done
--force                 Skip confirmation prompts
-v, --verbose           Verbose output
-q, --quiet             Minimal output
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `BAKAUDIT_BACKUP_DIR` | `/home/devuser/backups` | Where to store backups |
| `BAKAUDIT_MAX_AGE` | `168` | Max backup age in hours (7 days) |
| `BAKAUDIT_RETENTION` | `30` | Retention period in days |

## Health Scoring

Each database is scored 0-100:

| Factor | Penalty |
|--------|---------|
| No backup exists | -100 |
| Backup > 4× max age | -80 |
| Backup > 2× max age | -50 |
| Backup > max age | -25 |
| File < 1KB (possibly corrupt) | -30 |
| Only 1 backup (no redundancy) | -10 |

Grades: **A** (80+) / **B** (60+) / **C** (40+) / **D** (20+) / **F** (<20)

## Supported Databases

| Type | Backup Method | Restore Method |
|------|--------------|----------------|
| PostgreSQL | `pg_dump` / `pg_dumpall` | `psql` |
| MySQL/MariaDB | `mysqldump` | `mysql` |
| Redis | `BGSAVE` + copy dump.rdb | Copy dump.rdb + restart |

## Examples

```bash
# Full audit
bakaudit

# Backup everything
bakaudit backup

# Backup specific container
bakaudit backup coolify-db

# JSON output for monitoring
bakaudit audit -f json

# Preview cleanup
bakaudit cleanup --dry-run

# Volume analysis
bakaudit volumes

# List backups
bakaudit list

# Schedule daily backups at 3am
bakaudit schedule daily

# Restore a backup
bakaudit restore /home/devuser/backups/coolify-db_20260301_030334.sql.gz coolify-db
```

## License

MIT
