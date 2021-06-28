There are several major components to the PUB / SUB process. These components include:
*Publication System – Manages data that will be consumed by other systems. Creates notification records that define the data set and its location.
*Sftp – Any file transfers are managed via stfp. Data files are written to a specific vendor directory. When the data transmission is complete a control file should be written to notify subscribers that data can be consumed.
*Table – Direct database pulls are managed based on the meta data schedule setup in the control structures: publisher and publication.
*SSIS – Monitors Publication Systems for new notification records. Identifies all Subscribing systems that will consume a specific publication. Distributes notification records to all subscribers that consume a publication. Initiates ETL jobs to move data from publisher to subscriber. Persists load completion status for completed ETL jobs. Notifies publisher of data feed process completion.
*Subscribing System – Captures notifications transmitted from EBS through exposed control APIs. Receives data payloads from ETL transmissions.
*ETL – Initiated by SSIS transfers data payload from publisher to subscriber. Sends process completion notification to EBS web service.
The system interaction is defined below.
## Sequence Diagram, Data Hub and Posting Groups
 
##	State Diagrams
###	Issue
Records in the issue tables will transition through several states:
*Issue Prepared ‘IP’ – Issue is prepared on the publishing system. The file is ready or table populated. Datahub sets this status and it is the initial state for an issue.
*Issue Staging ‘IS’ – Issue is currently being loaded onto local staging tables. This status is set when the ETL to load the publication is initiated.
*Issue Loaded ‘IL’ – The external data source has been loaded to it respective staging table. (Notification can now be sent). This status is set with the staging ETL process is completed successfully.
*Issue Notify ‘IN’ – All subscribers have been notified that data is ready to be consumed by the subscriber. This is set by a trigger on Distribution when all distributions for a specific issue have been notified. 
*Issue Complete ‘IC’ – Issue has been consumed by subscribing systems. This is set by a trigger on Distribution when all distributions for a specific issue have been completed.
*Issue Failed ‘IF’ – If any distribution for an issue has failed the issue is set to failed.
*Issue Archived ‘IA’ – The stage table has been consumed by all subscribers and has been archived and lastly removed from the staging table.
*Issue Retry ‘IR’ – The issue record failed due to some reason and it needs to be retried.
 
6.2.2	Distribution
Records in the issue tables will transition through several states:
•	Distribution Awaiting Notification ‘DN’ – Issue record was created and the trigger created a distribution record as well. 
•	Distribution Notification Sent ‘DT’ – Distribution has been notified to the subscribing systems posting group controls.
•	Data Load Complete ‘DC’ – Distribution has been consumed by subscribing systems.
•	Distribution Failed ‘DF’ – Distribution has failed to be consumed by subscribing system
 
6.2.3	Posting Group Processing
Posting group processing allows users to determine the overall state of all process that run during a given day.
•	Posting Group Ready ‘PI’ – Posting group has had at least on child process completed and is getting the initial entry in the PostingGroupProcessing table.
•	Posting Group Queued ‘PQ’ - The posting group is now being called for execution. This status is set by ExecutePostingGroup.
•	Posting Group Processing ‘PP’ - The package for loading the posting group is running.
•	Posting Group Complete ‘PC’ - Posting Group has completed.
•	Posting Group Failed ‘PF’ - Posting Group has failed to complete.
 
6.3	SSIS Notification Processes
DataHub’s SSIS will manage publisher subscriber relationships between systems that need to transfer data. A publisher will write a publication record to its locally managed publication entity or an exposed web service. If these services are not available datahub will actively look for data based on ctl meta data. The ETL processes will be invoked via the Data Hub for new publications. Upon completion of all subscribers’ consumption of the publisher’s data a notification must be written to the publication system stating that the source data can be purged.
6.3.1	SLAs
This procedure gathers all the relevant information required by DataHub to process new data into the staging system. FTP and SHARE locations are returned for file-based connectors. TBL connectors are automatically entered when the interval is met.

Interval processing comes in three flavors. 
1) Is SLA Met - Determines if the specified SLA has been exceeded. The SLA must be exceeded in order for the publication to be processed. Logic: Replace the current
date time with the SLA. If that time <= current time, the SLA is met.
2) Is Interval Met - Determines if the interval has passed since the last issue for the publication was inserted. Logic: Take the last execution for the publication and replace it with the SLA. Add the interval to that value. If that <= Current data time the interval is met.
3) Is History Met - If files arrive late there must be a method for getting processes back on their normal calendar. This check allows for catchup. Logic: Take the last execution and replace value with the SLA component. Subtract the interval. Gather a count of issues for the specific publication within the lookback window. If there are <= 1 the history is met. Otherwise, history is not met.

The SLA time must be met in order to process. If either the Interval or History are met the publication may process.
6.4	Data Hub Retry Scenarios
6.4.1	Data Hub Exceeds Threshold
There will be instance when data hub processes become “stuck”. That is an package that was kicked off takes much longer than any previous run. In this instance we want to kill the initial load of an issue and retry the load process.
6.4.1.1	Precondition
An issue was attempted to load. 
6.4.1.2	Action
6.4.1.3	Postcondition
