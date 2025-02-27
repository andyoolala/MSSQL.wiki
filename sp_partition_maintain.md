CREATE PROCEDURE ManageMonthlyPartitions
AS
BEGIN
    SET NOCOUNT ON;

    DECLARE @PartitionFunctionName NVARCHAR(128) = 'PF_Monthly'
    DECLARE @PartitionSchemeName NVARCHAR(128) = 'PS_Monthly'
    DECLARE @TableName NVARCHAR(128) = 'YourPartitionedTable'  -- 你的表名
    DECLARE @NextMonth INT = YEAR(GETDATE()) * 100 + MONTH(GETDATE()) + 1
    DECLARE @OldestMonth INT = YEAR(DATEADD(MONTH, -12, GETDATE())) * 100 + MONTH(DATEADD(MONTH, -12, GETDATE()))
    DECLARE @NewFileGroup NVARCHAR(128) = 'FG_' + CAST(@NextMonth AS NVARCHAR)
    DECLARE @SQL NVARCHAR(MAX) = ''
    DECLARE @BoundaryValue INT

    -- 獲取當前最大的 Partition 邊界
    SELECT @BoundaryValue = MAX(value)
    FROM sys.partition_range_values
    WHERE function_id = (SELECT function_id FROM sys.partition_functions WHERE name = @PartitionFunctionName)

    -- 新增 Partition
    IF @BoundaryValue IS NULL OR @BoundaryValue < @NextMonth
    BEGIN
        SET @SQL = @SQL + 'ALTER PARTITION SCHEME ' + @PartitionSchemeName + ' NEXT USED ' + @NewFileGroup + ';' + CHAR(10)
        SET @SQL = @SQL + 'ALTER PARTITION FUNCTION ' + @PartitionFunctionName + ' SPLIT RANGE (' + CAST(@NextMonth AS NVARCHAR) + ');' + CHAR(10)
    END

    -- 查找舊 Partition 的 `partition_number`
    DECLARE @OldPartitionNumber INT
    SELECT @OldPartitionNumber = p.partition_number
    FROM sys.partitions p
    JOIN sys.destination_data_spaces dds ON p.partition_number = dds.destination_id
    JOIN sys.partition_schemes ps ON dds.partition_scheme_id = ps.data_space_id
    JOIN sys.partition_functions pf ON ps.function_id = pf.function_id
    JOIN sys.partition_range_values prv ON pf.function_id = prv.function_id
    WHERE pf.name = @PartitionFunctionName AND prv.value = @OldestMonth

    -- 如果存在舊 Partition，則 TRUNCATE 該 Partition
    IF @OldPartitionNumber IS NOT NULL
    BEGIN
        SET @SQL = @SQL + 'ALTER TABLE ' + @TableName + ' SWITCH PARTITION ' + CAST(@OldPartitionNumber AS NVARCHAR) + ' TO Temp_TruncateTable;' + CHAR(10)
        SET @SQL = @SQL + 'TRUNCATE TABLE Temp_TruncateTable;' + CHAR(10)
        SET @SQL = @SQL + 'ALTER PARTITION FUNCTION ' + @PartitionFunctionName + ' MERGE RANGE (' + CAST(@OldestMonth AS NVARCHAR) + ');' + CHAR(10)
    END

    -- 顯示 SQL 讓 DBA 執行
    PRINT @SQL;
END;