- Show full processlist
```
SELECT * from pg_stat_activity;
```

- Create user and DB
```
su - postgres
createdb db_name
createuser user_name
psql
postgres=# alter user userName with encrypted password 'mypass';
postgres=# grant all privileges on database dbName to userName;
postgres=#\l
```

- User listing
```
psql
postgres=#\du
```

- Show database size
```
SELECT pg_size_pretty(pg_database_size('my_database'));
```

- Show all database and size
```
SELECT pg_database.datname,pg_size_pretty(pg_database_size(pg_database.datname)) AS size FROM pg_database;
```

- Show table size
```
SELECT pg_size_pretty(pg_relation_size('my_table'));
```

- Show all table size
```
SELECT relname AS "relation", pg_size_pretty (pg_total_relation_size (C .oid)) AS  "total_size" FROM pg_class C LEFT JOIN pg_namespace N ON (N.oid = C .relnamespace)
WHERE nspname NOT IN ('pg_catalog', 'information_schema' ) AND C .relkind <> 'i'
AND nspname !~ '^pg_toast' ORDER BY pg_total_relation_size (C .oid) DESC
```

- Show table size with index
```
SELECT pg_size_pretty(pg_total_relation_size('my_table'));
```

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

- Show the old queries (more than x days)
```
select datname, backend_start from pg_stat_activity where (NOW() - pg_stat_activity.query_start) > INTERVAL '2 days' ; 
```

- Listing all databases
```
# psql -qt -c "select datname from pg_database;" | egrep -v 'template0|template1|postgres'
for database in `cd /tmp && su postgres -c "echo \"SELECT datname FROM pg_database;\" | psql | tail -n +3 | head -n -2 | egrep -v 'template0|template1|postgres'"`
do
done
```

- Listing all tables and do a select count(*)
```
for i in `psql -q -t -c "\c DATABASE_NAME" -c "\dt" | awk '{print $3}'`; do psql -U postgres -c '\c DATABASE_NAME' -c "select count(*) from $i ;" ; done
```

- Show activy by database
```
SELECT datname, COUNT(datid) FROM pg_stat_activity GROUP BY datname;
```