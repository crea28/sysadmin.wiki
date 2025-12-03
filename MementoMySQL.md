# Memento MySQL

## Memento CLI

# MySQL/MariaDB Cheat Sheet

| Command | Description |
|---------|-------------|
| mysql -h <host> -u <user> -p | Connect to MySQL/MariaDB server |
| CREATE DATABASE database_name; | Create a database |
| USE database_name; | Select a database to use |
| SHOW DATABASES; | List all databases |
| SHOW TABLES; | List all tables in the selected database |
| CREATE TABLE table_name (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(100), age INT, created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP); | Create a table |
| INSERT INTO table_name (name, age) VALUES ('John Doe', 30); | Insert data into a table |
| SELECT * FROM table_name; | Select all data from a table |
| SELECT * FROM table_name WHERE age > 25; | Select data with a condition |
| UPDATE table_name SET age = 35 WHERE id = 1; | Update data in a table |
| DELETE FROM table_name WHERE id = 1; | Delete data from a table |
| DROP TABLE table_name; | Drop a table |
| CREATE USER 'username'@'localhost' IDENTIFIED BY 'password'; | Create a new user |
| GRANT ALL PRIVILEGES ON database_name.* TO 'username'@'localhost'; | Grant privileges to a user |
| SET PASSWORD FOR 'username'@'localhost' = PASSWORD('new_password'); | Change a user password |
| START TRANSACTION; | Begin a transaction |
| COMMIT; | Commit a transaction |
| ROLLBACK; | Rollback a transaction |
| mysqldump -u <user> -p <database_name> > backup.sql | Backup a database |
| mysql -u <user> -p <database_name> < backup.sql | Restore a database from a backup |
| CREATE INDEX index_name ON table_name (column_name); | Create an index on a column |
| SELECT * FROM table1 INNER JOIN table2 ON table1.column = table2.column; | Join two tables |
| CREATE VIEW view_name AS SELECT name, age FROM table_name WHERE age > 30; | Create a view |
| DROP VIEW view_name; | Drop a view |
| SHOW COLUMNS FROM table_name; | Show the schema of a table |
| EXIT; | Exit the MySQL/MariaDB shell |
| HELP <sql_command>; | Get help on a specific command in MySQL/MariaDB |
| SOURCE /path/to/file.sql; | Execute SQL commands from a file |
| SHOW GRANTS FOR 'username'@'localhost'; | Show user privileges |
| CREATE TRIGGER trigger_name BEFORE INSERT ON table_name FOR EACH ROW BEGIN -- Trigger body END; | Create a trigger |
| CREATE FUNCTION function_name RETURNS return_type BEGIN -- Function body END; | Create a function |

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

### Bypass quickly error in replication
```
mysql
show slave status \G;
stop slave;
set global sql_slave_skip_counter = 1;
start slave;
show slave status \G;
```

Analyze the error from "show slave status \G;" output and fix it

### List all databases and count the number of tables
> SELECT SCHEMA_NAME AS DATABASE_NAME, COUNT(TABLE_NAME) AS NUMBER_OF_TABLES FROM INFORMATION_SCHEMA.SCHEMATA LEFT JOIN INFORMATION_SCHEMA.TABLES ON SCHEMATA.SCHEMA_NAME = TABLES.TABLE_SCHEMA GROUP BY SCHEMA_NAME ORDER BY DATABASE_NAME;

### Purge binary logs
> SHOW BINARY LOGS ; 

> PURGE BINARY LOGS BEFORE '2025-01-01 01:00:00';

> PURGE BINARY LOGS TO 'mysql-bin.005775';

### Dump specific "time" datas
> mysqldump --single-transaction --events --databases MY_DATABASE --tables MY_TABLE --where="MY_FIELD like 'DATE%'"

### Print dates and select count
> select DATE_FORMAT(MY_FIELD,'%Y-%m-%d'), count(*) from MY_TABLE where `MY_FIELD` > 'DATE' group by 1;

### Extract a binlog file

> mysqlbinlog mysql-bin.000001 --base64-output=DECODE-ROWS --verbose > mysql-bin.000001.sql

### Replay a binlog file 

> mysqlbinlog mysql-bin.000001 | mysql --force
