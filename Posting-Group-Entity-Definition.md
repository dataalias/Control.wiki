5.8	Posting Group Schema
 
For a complete listing of attributes, data types and further schema definition review the ER Studio model.
5.9	PostingGroup
The Posting Group table contains the play sheet for the ETL jobs processing on the data warehouse. This table manages the actual process name (jobs or packages) that are executed as part of each “day’s” batch. 
|Attribute Name|Data Type|Nullable|Description|
|--|--|--|--|
|PostingGroupId|	int|	FALSE|	Identity primary key value for the table
|PostingGroupCode|	varchar(100)|	FALSE|	Code value that uniquely identifies the posting group
|PostingGroupName|	varchar(250)|	FALSE|	Full name of the posting group.
|PostingGroupDesc|	varchar(max)|	TRUE|	Additional details associated with the posting group.
|PostingGroupCategory|	varchar(50)|	TRUE|	Allows for categorization of posting groups. This is not system enforced.
|PostingGroupCategoryDesc|	varchar(max)|	TRUE|	Description for the posting group category.
|IntervalCode|	varchar(20)|	FALSE|	Identifies the interval / frequency the posting group is anticipated to run.
|IntervalLength|	int|	FALSE|	|
|SSISFolder|	varchar(255)|	FALSE|	SSIS Process to run.
|SSISProject|	varchar(255)|	FALSE|	SSIS Process to run.
|SSISPackage|	varchar(255)|	FALSE|	SSIS Process to run.
|DataFactory|			|||Azure Data Factory process to run.
|DataFactory|			|||Azure Data Factory process to run.
|SQL Agent Job|			|||SQL Agent Job to run.
|SQL Stored Procedure|		|||	SQL Server Stored Procedure to run.
|IsActive|	bit|	FALSE|	Defines if the posting group is currently active.
|IsRoot|	bit|	FALSE|	Identifies if the posting group is a root|

## PostingGroupsDependency
This table identifies the relationship between processes by identifying the predecessors (child) and dependent (parent) jobs that run each day. A parent requires at least one or more child to complete its execution before it (the parent) can be executed. This table allows for any level of nesting and matching of processes.

|Attribute Name|Data Type|Nullable|Description|
|--|--|--|--|
|PostingGroupDependencyId|	int|	FALSE|	PostingGroupDependencyId
|ChildId|	int	|FALSE	|ChildId – As child processes complete the parent can run.
|ParentId|	int	|FALSE	|ParentId – Identifies the posting group to run when specific child processes are complete.
			
			
## PostingGroupBatch
The posting group batch is used to uniquely identify a single period (day’s) batch. The id generated from this table is paired with the posting group table to generate the posting group processing records needed to complete a batch cycle.
|Attribute Name|Data Type|Nullable|Description|
|--|--|--|--|
|PostingGroupBatchId|int (10) |NO||
|DateId|int (10) |NO||
|CreatedBy|varchar (50) |NO||
|CreatedDtm|datetime (3) |NO||
|ModifiedBy|varchar (50) |YES||
|ModifiedDtm|datetime (3) |YES||
			
## PostingGroupProcessing
Each time data is completed staging or a set of posting group dependencies are met a record will be added to this table indicate the next process to run and  its status.

|Attribute Name|Data Type|Nullable|Description|
|--|--|--|--|
|PostingGroupProcessingId|bigint (19) |NO||
|PostingGroupBatchId|int (10) |NO||
|PostingGroupId|int (10) |NO||
|PostingGroupStatusId|int (10) |NO||
|PGPBatchSeq|bigint (19) |NO||
|SrcBatchSeq|bigint (19) |NO||
|ProcessingModeCode|varchar (20) |NO||
|DateId|int (10) |NO||
|StartTime|datetime (3) |YES||
|EndTime|datetime (3) |YES||
|DurationChar|varchar (20) |NO||
|DurationSec|int (10) |NO||
|RecordCount|int (10) |NO||
|RetryCount|int (10) |NO||
|IssueId|bigint (19) |NO||
|DistributionId|bigint (19) |NO||
|ETLExecutionID|int (10) |YES||
|CreatedBy|varchar (50) |NO||
|CreatedDtm|datetime (3) |NO||
|ModifiedBy|varchar (50) |YES||
|ModifiedDtm|datetime (3) |YES||	
			
			
			
			

## ProcessingMethod
Determines what type of process will be executed to manage the ETL. SSIS, SQL Server Job, Data Factory PipeLine
|Attribute Name|Data Type|Nullable|Description|
|--|--|--|--|
|ProcessingMethodId|int (10) |no||
|ProcessingMethodCode|varchar (20) |no||
|ProcessingMethodName|varchar (250) |no||
|ProcessingMethodDesc|varchar (1000) |no||
|CreatedBy|varchar (50) |no||
|CreatedDtm|datetime (3) |no||
|ModifiedBy|varchar (50) |yes||
|ModifiedDtm|datetime (3) |yes||
		
### Values
|Code|	Name|	Description|
|--|--|--|
|SQLJ|	SQL Job|	The down stream posting group is fired vis a Microsoft SQL Server Agent Job.
|ADFP|	Data Factory Pipeline|	The downstream posting group is fired via a Microsoft Azure Data Factory Pipeline.
|SSIS|	SQL Server Integration Services|	The downstream posting group is fired via a Microsoft SQL Server Information Services ETL package.
|SQLP|	SQL Stored Procedure|	The downstream posting group is fired via a Microsoft SQL Server Stored Procedure (T-SQL).

## ProcessingMode
Determines the mode the process will run in Normal, Retry, Initial Load, Restatement
|Attribute Name|Data Type|Nullable|Description|
|--|--|--|--|
|ProcessingModeId|int (10) |no||
|ProcessingModeCode|varchar (20) |no||
|ProcessingModeName|varchar (250) |no||
|ProcessingModeDesc|varchar (1000) |no||
|CreatedBy|varchar (50) |no||
|CreatedDtm|datetime (3) |no||
|ModifiedBy|varchar (50) |yes||
|ModifiedDtm|datetime (3) |yes||		
### Values
|Code|	Name|	Description|
|--|--|--|
|INIT|	Initial|	The process is intended to run for the first time. This characteristically has some special processing in the form of load a great deal of historical information.|
|NORM|	Normal|	The process is intended to run during a regular interval. This characteristically pulls any changes from the source and loads them to the target.|
|RETRY|	Retry|	If a normal process fails, the posting group can be set to retry. In this instance there is a clean up of any failed processes and associated data. Then the process will attempt to run normally again.|
|REST|	Restatement|	An intentional rerun of the process over a given time period with logic that differs from the original. Can also be employed to rerun a normal process during a time period that is known to have bad data.|
## An Example
### Posting Group
Defines a specific unit of work that will be executed within the system. Five units of work need to complete. Three files must be loaded followed by a dimension load and finally a fact load.
|Posting Group Id|	Posting Group Name|
|--|--|
|…||			
|10|	Product|
|11|	Staff|
|12|	Sales|
|13|	Product Staff Dim Load|
|14|	Sales Fact Load|
|…|		|	
###	Posting Group Dependency
Defines the order posting group will execute.
|Posting Group Dependency Id|	Parent Posting Group Id|	Child Posting Group Id|	Dependency Name|
|--|--|--|--|
|…|||			
|100|13|10|Product Staff Dim Load|
|101|13|11|Product Staff Dim Load|
|102|14|13|Sales Fact Load|
|103|14|12|Sales Fact Load|
|…|||			
### Posting Group Batch
Identifies a single day’s set of work.
|PostingGroupBatchId|DateInt		|
|--|--|
|…||
			
###	Posting Group Processing
Highlights each execution of a posting group.

