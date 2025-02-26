## View recently rrror log with table

```
DECLARE  @SQLErrorLog TABLE
(
        LogDate     DATETIME
       ,ProcessInfo	NVARCHAR(12)
       ,LogText     NVARCHAR(3999)
)
 
INSERT INTO @SQLErrorLog
(
	LogDate
   ,ProcessInfo
   ,LogText
)
EXEC sp_readerrorlog;
 
SELECT * FROM @SQLErrorLog order by 1 desc; 

```