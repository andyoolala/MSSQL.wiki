## sp_hadr_monitor

CREATE　PROCEDURE [dbo].[sp_hadr_monitor] 
(
@operatorname nvarchar(max),
@profile_name nvarchar(max),
@apname nvarchar(24),
@mailtrigger int = 0
)
AS

DECLARE @body nvarchar(max)
DECLARE @xml nvarchar(max)
DECLARE @subject nvarchar(max)
DECLARE @OperatorEmailAddress nvarchar(100)
DECLARE @svrname nvarchar(24)
DECLARE @subject_sms nvarchar(50)
DECLARE @body_sms nvarchar(50)
select @svrname=@@servername

BEGIN

SELECT rcs.replica_server_name,
	  rs.[role_desc], 
      rs.[connected_state_desc],
      CASE WHEN rs.[recovery_health_desc] is NULL THEN 'NONE' else [recovery_health_desc] END AS [recovery_health_desc],
      rs.[synchronization_health_desc]
	  INTO #TEMP
      FROM [master].[sys].[dm_hadr_availability_replica_states] rs inner join
	   [master].[sys].[dm_hadr_availability_replica_cluster_states] rcs 
	   on rs.replica_id=rcs.replica_id and rs.group_id=rcs.group_id

SET @body ='<html><body>
<H3>SQL Server AlwaysOn Health Info</H3>
<H3>Host Name : '+@svrname+'</H3>
<H3>Application : '+@apname+'</H3>
<H4>Description : </H4>
<H4>SQL Server AlwaysOn Health Status . Login with SSMS and view AG dashboard for more informations  </H4>
<table border = 1> 
<tr>
<th> Server Name </th> <th> AG Role </th> <th> Connected State </th> <th> Recovery Health </th><th> Synchronize Health </th></tr>'


SET @xml = CAST(( SELECT replica_server_name AS 'td','',
	  [role_desc] AS 'td','', 
      [connected_state_desc] AS 'td','',
      [recovery_health_desc] AS 'td','',
      [synchronization_health_desc] AS 'td'
	  FROM #TEMP
	  FOR XML PATH('tr'),TYPE  ) AS  NVARCHAR(MAX))

IF EXISTS (select 1  from #TEMP where  connected_state_desc <> 'CONNECTED' OR synchronization_health_desc <> 'HEALTHY' OR (role_desc='PRIMARY' and recovery_health_desc <> 'ONLINE') ) 
BEGIN select @mailtrigger=1 END

SET @body = @body + @xml +'</table></body></html>'
SET @subject = '['+@svrname +']SQL Server AlwaysOn Health Notice'

SET @OperatorEmailAddress = (SELECT email_address 
                             FROM msdb.dbo.sysoperators
                             WHERE [name] = @operatorname)

IF @mailtrigger=1
BEGIN
exec msdb.dbo.sp_send_dbmail
@profile_name=@profile_name, 
@recipients=@OperatorEmailAddress,
@subject= @subject,
@body=@body,
@body_format=HTML 
END

SET @subject_sms = '['+@svrname +']SQL Server AlwaysOn Health Usage Alert'

DROP TABLE  #TEMP

END
GO


## sp_filegroup_monitor
CREATE　PROCEDURE [dbo].[sp_filegroup_monitor] 
(
@operatorname nvarchar(max),
@profile_name nvarchar(max),
@apname nvarchar(24),
@threshold int = 80,
@mailtrigger int = 0
)
AS

DECLARE @body nvarchar(max)
DECLARE @xml nvarchar(max)
DECLARE @subject nvarchar(max)
DECLARE @OperatorEmailAddress nvarchar(100)
DECLARE @svrname nvarchar(24)
DECLARE @subject_sms nvarchar(50)
DECLARE @body_sms nvarchar(50)
select @svrname=@@servername

BEGIN
CREATE TABLE  #fg  (  database_name sysname,filegroup_name sysname,[Allocated space(MB)] Decimal(15,2),[Max Allocate space(MB)]  Decimal(15,2),[Used space(MB)] Decimal(15,2),[Percent Used] int) 
 EXEC  sp_msforeachdb  ' 
use ? 
insert into #fg select
db_name() database_name,
c.groupname filegroup_name,
CONVERT (Decimal(15,2),ROUND(SUM(c.size)/128.000,2)) [Allocated space(MB)],
CONVERT (Decimal(15,2),ROUND(SUM(c.maxsize)/128.000,2)) [Max Allocate space(MB)],
CONVERT (Decimal(15,2),ROUND(SUM(c.sizeused)/128.000,2)) [Used space(MB)],
CONVERT (Decimal(15,2),CAST(SUM(c.sizeused) AS FLOAT)/CAST(SUM(c.maxsize) AS FLOAT))*100 [Percent Used]
from
(
select b.groupname,a.name,a.filename,a.size,case when a.maxsize=-1 and a.growth=0 then a.size
	 when a.maxsize=-1 and a.growth<>0 then NULL
	 when a.maxsize<>-1 then a.maxsize end maxsize,FILEPROPERTY(a.Name,''SpaceUsed'') sizeused
FROM dbo.sysfiles a (NOLOCK)
JOIN sysfilegroups b (NOLOCK) ON a.groupid = b.groupid
) c
group by c.groupname
' 
SET @body ='<html><body>
<H3>SQL Server Datafile Usage Info</H3>
<H3>Host Name : '+@svrname+'</H3>
<H3>Application : '+@apname+'</H3>
<H4>Description : </H4>
<H4>It''s refer to the file space is auto increment when columns [Max Allocate space(MB)] & [Percent Used] shows Zero(0)  </H4>
<H4>In these case ,please take care the usage of the disk partition which the data files reside on .  </H4>
<table border = 1> 
<tr>
<th> DatabaseName </th> <th> FilegroupName </th> <th> Allocated space(MB) </th> <th> Max Allocate space(MB) </th><th> Used space(MB) </th><th> Percent Used </th></tr>'


SET @xml = CAST(( SELECT database_name AS 'td','',filegroup_name AS 'td','', [Allocated space(MB)] AS 'td','',
case when [Max Allocate space(MB)] is NULL then 0 else [Max Allocate space(MB)]  END AS 'td','',[Used space(MB)] AS 'td','',
case when [Percent Used] >= @threshold Then 'color:red;font-weight:bold' END [td/@style],
case when [Percent Used] is NULL then 0 else [Percent Used] end AS 'td'
FROM #fg
FOR XML PATH('tr'),TYPE   ) AS  NVARCHAR(MAX))

IF EXISTS (select 1  from #fg where  [Percent Used] >= @threshold) BEGIN select @mailtrigger=1 END

SET @body = @body + @xml +'</table></body></html>'
SET @subject = '['+@svrname +']SQL Server Filegroup Usage Notice'

SET @OperatorEmailAddress = (SELECT email_address 
                             FROM msdb.dbo.sysoperators
                             WHERE [name] = @operatorname)
IF @mailtrigger=1
BEGIN
exec msdb.dbo.sp_send_dbmail
@profile_name=@profile_name, 
@recipients=@OperatorEmailAddress,
@subject= @subject,
@body=@body,
@body_format=HTML 
END

DROP TABLE  #fg

END
GO

## sp_job_monitor

CREATE　PROCEDURE [dbo].[sp_job_monitor] 
(
@operatorname nvarchar(max),
@profile_name nvarchar(max),
@apname nvarchar(24),
@threshold int = 60,
@mailtrigger int = 0
)
AS

DECLARE @body nvarchar(max)
DECLARE @xml nvarchar(max)
DECLARE @subject nvarchar(max)
DECLARE @OperatorEmailAddress nvarchar(100)
DECLARE @svrname nvarchar(24)
select @svrname=@@servername

BEGIN
CREATE TABLE  #jtemp  (  Job_Name nvarchar(128),Run_Requested_Date　datetime,Elapsed int )

insert into #jtemp
SELECT
    job.Name, --nvarchar(128)
	activity.run_requested_Date, --datetime
    datediff(minute, activity.run_requested_Date, getdate()) AS Elapsed --datetime
FROM
    msdb.dbo.sysjobs_view job (NOLOCK)
        INNER JOIN msdb.dbo.sysjobactivity activity (NOLOCK)
        ON (job.job_id = activity.job_id) 
WHERE
    run_Requested_date is not null
    AND start_execution_date is not null
    AND stop_execution_date is null
    AND activity.session_id=(select max(session_id) from msdb.dbo.syssessions)


IF EXISTS (select 1 from #jtemp where Elapsed > @threshold ) BEGIN select @mailtrigger=1 END

SET @body ='<html><body>
<H3>SQL Server Job Monitor</H3>
<H3>Host Name : '+@svrname+'</H3>
<H4>Description : </H4>
<H4>The notice is used to remind SQL Server job running too long</H4>
<H4>[Elapsed Time threshold] : '+convert(nvarchar(10),@threshold)+' </H4>
<table border = 1> 
<tr>
<th> Job_Name </th> <th> Run_Requested_Date </th><th> Elapsed </th></tr>'

SET @xml = CAST((SELECT Job_Name AS 'td','',
Run_Requested_Date　as 'td','',
Elapsed AS 'td'
FROM #jtemp
FOR XML PATH('tr'),TYPE) AS NVARCHAR(MAX))

SET @body = @body + @xml +'</table></body></html>'
SET @subject = '['+@svrname +'] SQL Server Job Monitor'

SET @OperatorEmailAddress = (SELECT email_address 
                             FROM msdb.dbo.sysoperators
                             WHERE [name] = @operatorname)

IF @mailtrigger=1
BEGIN
exec msdb.dbo.sp_send_dbmail
@profile_name=@profile_name, 
@recipients=@OperatorEmailAddress,
@subject= @subject,
@body=@body,
@body_format=HTML 
END

DROP TABLE  #jtemp

END
GO

## sp_logfile_monitor
CREATE　PROCEDURE [dbo].[sp_logfile_monitor] 
(
@operatorname nvarchar(max),
@profile_name nvarchar(max),
@apname nvarchar(24),
@threshold int = 80,
@threshold_s int = 10240,
@mailtrigger int = 0,
@smstrigger int = 0
)
AS

DECLARE @body nvarchar(max)
DECLARE @xml nvarchar(max)
DECLARE @subject nvarchar(max)
DECLARE @OperatorEmailAddress nvarchar(100) 
DECLARE @svrname nvarchar(24)
DECLARE @subject_sms nvarchar(50)
DECLARE @body_sms nvarchar(50)
select @svrname=@@servername

BEGIN
CREATE TABLE  #lf  (  database_name sysname,[Total_Space_MB]　decimal(10,1),[Percent_Used] int) 
 EXEC  sp_msforeachdb  ' 
use ? 
insert into #lf select
db_name() database_name,
cast((total_log_size_in_bytes)*1.0/1024/1024 as decimal(10,1))
as Total_Space_MB,
cast(used_log_space_in_percent AS INT)
AS Percent_Used
from sys.dm_db_log_space_usage　(NOLOCK)
' 
SET @body ='<html><body>
<H3>SQL Server Datafile Usage Info</H3>
<H3>Host Name : '+@svrname+'</H3>
<H3>Application : '+@apname+'</H3>
<H4>Description : </H4>
<H4>The notice is used to prevent SQL Server transaction log growth abnormally </H4>
<H4>[size threshold] : '+convert(nvarchar(10),@threshold_s)+'   [usage threshold] : '+convert(nvarchar(3),@threshold)+' </H4>
<table border = 1> 
<tr>
<th> DatabaseName </th> <th> Total_Space(MB) </th><th> Percent_Used </th></tr>'


SET @xml = CAST(( SELECT database_name AS 'td','',
case when [Total_Space_MB] >= @threshold_s Then 'color:red;font-weight:bold' END [td/@style],
[Total_Space_MB]　as 'td','',
case when [Percent_Used] >= @threshold Then 'color:red;font-weight:bold' END [td/@style],
case when [Percent_Used] is NULL then 0 else [Percent_Used] end AS 'td'
FROM #lf
FOR XML PATH('tr'),TYPE   ) AS  NVARCHAR(MAX))

IF EXISTS (select 1  from #lf where  [Percent_Used] >= @threshold　or [Total_Space_MB] >= @threshold_s ) BEGIN select @mailtrigger=1 END

SET @body = @body + @xml +'</table></body></html>'
SET @subject = '['+@svrname +']SQL Server Logfile Usage Notice'

SET @OperatorEmailAddress = (SELECT email_address 
                             FROM msdb.dbo.sysoperators
                             WHERE [name] = @operatorname)

IF @mailtrigger=1
BEGIN
exec msdb.dbo.sp_send_dbmail
@profile_name=@profile_name, 
@recipients=@OperatorEmailAddress,
@subject= @subject,
@body=@body,
@body_format=HTML 
END

DROP TABLE  #lf

END
GO
