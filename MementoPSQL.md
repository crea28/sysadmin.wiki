# Memento PostgreSQL

## Memento PostgreSQL CLI

| Command | Description |
|-|-|
| psql -h <host> -U <user> -d <database> | PostgreSQL Connection|
| \c database | Connection to the database |
| \l | List all databases |
| \d table | Print schema of a table |
| \dt | List all tables from a database |
| \du | User listing |
| \q | Quit the cli interface |
| \h | Print help |
| \i path_of_file.sql | Run SQL command from file |
| CREATE EXTENSION pgcrypto; | Install a psql extension called pgcrypto |
| pg_dump -U <user> -h <host> -d <database> -F c -f path_to_backup | Backup a database |
| pg_restore -U <user> -h <host> -d <database> -F c path_to_backup | Restore a database |
| createuser username| Create a user called username |
| alter user username with encrypted password 'mypass'; | Modify the username password |

## SQL Queries

| Query | Description |
|-|-|
| SELECT * from pg_stat_activity;|Show full processlist|
| SELECT pg_size_pretty(pg_database_size('my_database'));|Show database my-database size|
| SELECT pg_database.datname,pg_size_pretty(pg_database_size(pg_database.datname)) AS size FROM pg_database;|Show all database and size|
| SELECT pg_size_pretty(pg_relation_size('my_table'));|Show table size|
| SELECT relname AS "relation", pg_size_pretty (pg_total_relation_size (C .oid)) AS  "total_size" FROM pg_class C LEFT JOIN pg_namespace N ON (N.oid = C .relnamespace) WHERE nspname NOT IN ('pg_catalog', 'information_schema' ) AND C .relkind <> 'i' AND nspname !~ '^pg_toast' ORDER BY pg_total_relation_size (C .oid) DESC|Show all table size|
| SELECT pg_size_pretty(pg_total_relation_size('my_table'));|Show table size with index|
| select pid,datname, backend_start from pg_stat_activity where (NOW() - pg_stat_activity.query_start) > INTERVAL '2 days' order by backend_start; |Show the old queries (more than x days)|
| SELECT datname, COUNT(datid) FROM pg_stat_activity GROUP BY datname;|Show activity by database|
| SELECT datname AS base_de_donnees,state,COUNT(*) AS nombre_sessions FROM pg_stat_activity WHERE datname IS NOT NULL GROUP BY datname, state ORDER BY base_de_donnees, nombre_sessions DESC;|Show activity by session (count)|
| SELECT pg_terminate_backend(<pid of the process>)|Kill Query|
| SELECT pg_cancel_backend(<pid of the process>)|Kill Query|

## Bash Scripting

- Listing all databases
```
psql -qt -c "select datname from pg_database;" | egrep -v 'template0|template1|postgres'
```
or
```
for database in `cd /tmp && su postgres -c "echo \"SELECT datname FROM pg_database;\" | psql | tail -n +3 | head -n -2 | egrep -v 'template0|template1|postgres'"`
do
done
```

## SQL Queries to test

- Show replication status (I have to confirm) on slave
```
select now() - pg_last_xact_replay_timestamp() AS replication_delay;
```

- Show replication status (I have to confirm) on server
```
 select client_addr, state, sent_location, write_location, flush_location, replay_location from pg_stat_replication;
```

- Create a full copy on a server
```
pg_basebackup -D ${path} -h ${ip_of_master} -U ${user} -W -P
```

- Listing all tables and do a select count(*)
```
for i in `psql -q -t -c "\c DATABASE_NAME" -c "\dt" | awk '{print $3}'`; do psql -U postgres -c '\c DATABASE_NAME' -c "select count(*) from $i ;" ; done
```