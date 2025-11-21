-- List All Database ldf Usages

```
DBCC SQLPERF(logspace)
```

-- Get ldf file Logic Name
```
USE @DATABASE
select name from sys.database_files where type = 1
```
-- Shrink files

`DBCC SHRINKFILE (@ldf_Logic_Name , @Size_MB)`
