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
