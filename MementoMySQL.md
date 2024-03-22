### Tools
- [MysqlTuner](https://github.com/major/MySQLTuner-perl)

### List Databases size
```
SELECT table_schema, round(sum(data_length+index_length)/1024/1024,4) AS "Size M" FROM information_schema.tables GROUP BY table_schema;
```

### List table size
```
SELECT table_name AS "Tables", round(((data_length + index_length) / 1024 / 1024), 2) "Size in MB" FROM information_schema. TABLES WHERE table_schema = "my_db";
```

### Enable the Slow Query Log without restart
```
mysql
SET GLOBAL slow_query_log=1;
SET GLOBAL slow_query_log_file='/var/log/mysql/mysql.slow.log';
SET GLOBAL long_query_time=3;
SET GLOBAL slow_query_log = 'ON';
FLUSH LOGS;
```
More information on [mariadb](https://mariadb.com/kb/en/slow-query-log-overview/)