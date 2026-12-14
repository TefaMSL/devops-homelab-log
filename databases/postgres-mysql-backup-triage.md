# PostgreSQL & MySQL Backup & Operations Triage Runbook

## PostgreSQL Quick Checks
```bash
sudo -u postgres psql -c "SELECT datname, pg_size_pretty(pg_database_size(datname)) FROM pg_database ORDER BY pg_database_size(datname) DESC;"
sudo -u postgres psql -c "SELECT state, count(*) FROM pg_stat_activity GROUP BY state;"
sudo -u postgres pg_dump -Fc appdb > /backup/appdb_$(date +%F).dump
```

## MySQL / MariaDB Quick Checks
```bash
mysql -e "SHOW GLOBAL STATUS LIKE 'Threads_connected';"
mysql -e "SHOW FULL PROCESSLIST;"
mysqldump --single-transaction --routines --events appdb | gzip > /backup/appdb_$(date +%F).sql.gz
```
