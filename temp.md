top_cpu_sql.sql
```
SELECT TOP 50
       query_stats.total_worker_time                                                                                                                                                  AS [total CPU time]
      ,query_stats.total_worker_time / (query_stats.execution_count * 1000)                                                                                                           AS [avg CPU Time MS]
      ,query_stats.total_elapsed_time / (query_stats.execution_count * 1000)                                                                                                          AS [avg Duration MS]
      ,CASE DATEDIFF(MINUTE, query_stats.creation_time, query_stats.last_execution_time)
         WHEN 0 THEN 0 ELSE CONVERT(decimal(16, 2), query_stats.total_worker_time * 1.0 / DATEDIFF(MINUTE, query_stats.creation_time, query_stats.last_execution_time) / 1000000) END AS CPUSecondsPerMinute
      ,query_stats.execution_count                                                                                                                                                    AS [executes]
      ,CASE DATEDIFF(MINUTE, query_stats.creation_time, query_stats.last_execution_time)
         WHEN 0 THEN 0 ELSE CONVERT(decimal(16, 2), query_stats.execution_count * 1.0 / DATEDIFF(MINUTE, query_stats.creation_time, query_stats.last_execution_time)) END             AS executionsPerMinute
      ,query_stats.total_logical_reads                                                                                                                                                AS [total logical reads]
      ,query_stats.total_logical_reads / query_stats.execution_count                                                                                                                  AS [avg logical reads]
      ,query_stats.total_logical_writes                                                                                                                                               AS [total logical writes]
      ,query_stats.total_logical_writes / query_stats.execution_count                                                                                                                 AS [avg logical writes]
      ,query_stats.creation_time                                                                                                                                                      AS creation_time
      ,query_stats.last_execution_time                                                                                                                                                AS last_execution_time
      ,query_stats.ProcName                                                                                                                                                           AS ProcName
      ,query_stats.DBName                                                                                                                                                             AS DBName
      ,query_stats.statement_text                                                                                                                                                     AS [statement text]
      ,TRY_CONVERT(XML, query_stats.query_plan)                                                                                                                                       AS ExecPlan
      ,query_stats.query_hash
FROM
(
  SELECT QS.*
        ,OBJECT_NAME(ST.objectid, ST.[dbid])  AS ProcName
        ,DB_NAME(ST.[dbid])                   AS DBName
        ,CONVERT(nvarchar(MAX), p.query_plan) AS query_plan
        ,SUBSTRING( ST.text
                   ,(QS.statement_start_offset / 2) + 1
                   ,((CASE statement_end_offset
                        WHEN-1 THEN DATALENGTH(ST.text) ELSE QS.statement_end_offset END - QS.statement_start_offset
                     ) / 2
                    ) + 1
                  )                           AS statement_text
  FROM sys.dm_exec_query_stats                    AS QS
  CROSS APPLY sys.dm_exec_sql_text(QS.sql_handle) AS ST
  OUTER APPLY sys.dm_exec_text_query_plan(QS.plan_handle, QS.statement_start_offset, QS.statement_end_offset) AS p
) AS query_stats
WHERE query_stats.last_execution_time >= DATEADD(MINUTE, -10, GETDATE())
ORDER BY 1 DESC;
```
view_table_need_compress.sql
```
SELECT 
    t.NAME AS TableName,
    s.Name AS SchemaName,
   p.data_compression_desc,
   'ALTER INDEX '+i.name+' ON '+s.name+'.'+t.name+' REBUILD PARTITION = ALL WITH (DATA_COMPRESSION = PAGE); ' AS SQL,
   CAST(ROUND(((SUM(a.total_pages) * 8) / 1024.00), 2) AS NUMERIC(36, 2)) AS TotalSpaceMB
FROM 
    sys.tables t
INNER JOIN      
    sys.indexes i ON t.OBJECT_ID = i.object_id
INNER JOIN 
    sys.partitions p ON i.object_id = p.OBJECT_ID AND i.index_id = p.index_id
INNER JOIN 
    sys.allocation_units a ON p.partition_id = a.container_id
LEFT OUTER JOIN 
    sys.schemas s ON t.schema_id = s.schema_id
WHERE 
    t.NAME NOT LIKE 'dt%' 
    AND t.is_ms_shipped = 0
    AND i.OBJECT_ID > 255 
	AND p.data_compression_desc='NONE' 
GROUP BY 
    t.Name, s.Name, p.data_compression_desc,'ALTER INDEX '+i.name+' ON '+s.name+'.'+t.name+' REBUILD PARTITION = ALL WITH (DATA_COMPRESSION = PAGE); '
ORDER BY 5 desc 

```

--schema sql server column masking

https://learn.microsoft.com/zh-tw/sql/relational-databases/security/dynamic-data-masking?view=sql-server-ver16


## create test table


```sql
CREATE TABLE dbo.Membership (
    MemberID INT IDENTITY(1, 1) NOT NULL PRIMARY KEY CLUSTERED,
    FirstName VARCHAR(100) NULL,
    LastName VARCHAR(100) NOT NULL,
    Phone VARCHAR(12)  NULL,
    Email VARCHAR(100)  NOT NULL,
    DiscountCode SMALLINT  NULL
);


INSERT INTO dbo.Membership (FirstName, LastName, Phone, Email, DiscountCode)
VALUES
('Roberto', 'Tamburello', '555.123.4567', 'RTamburello@contoso.com', 10),
('Janice', 'Galvin', '555.123.4568', 'JGalvin@contoso.com.co', 5),
('Shakti', 'Menon', '555.123.4570', 'SMenon@contoso.net', 50),
('Zheng', 'Mu', '555.123.4569', 'ZMu@contoso.net', 40);
GO
```

##  create column mask on exists table

```
ALTER TABLE dbo.Membership ALTER COLUMN FirstName ADD MASKED WITH (FUNCTION = 'partial(1, "xxxxx", 1)');
ALTER TABLE dbo.Membership ALTER COLUMN Email ADD MASKED WITH (FUNCTION = 'email()');
```

## grant unmask privileges

```
--sql server 2016只能這樣授權
GRANT UNMASK  to fdc;
--sql server 2022
GRANT UNMASK ON dbo.Membership to fdc;
GRANT UNMASK ON dbo.Membership(column) to fdc;

```

## check user's priveleges

SELECT 
    OBJECT_NAME(dp.major_id) AS object_name, 
    USER_NAME(dp.grantee_principal_id) AS grantee, 
    dp.permission_name, dp.state_desc 
FROM sys.database_permissions dp 
WHERE USER_NAME(dp.grantee_principal_id) IN ('$user_name');
