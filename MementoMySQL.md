### List Databases size
```
SELECT table_schema, round(sum(data_length+index_length)/1024/1024,4) AS "Size M" FROM information_schema.tables GROUP BY table_schema;
```

### List table size
```
SELECT table_name AS "Tables", round(((data_length + index_length) / 1024 / 1024), 2) "Size in MB" FROM information_schema. TABLES WHERE table_schema = "my_db";
```

