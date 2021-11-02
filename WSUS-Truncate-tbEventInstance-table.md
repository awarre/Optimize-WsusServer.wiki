# Description
Windows Server Update Services (WSUS) logs all client communication events to its database in the tbEventInstance table.

The size of this log can eventually cause a number of database errors including:
1. Reaching the maximum 10GB database size for Microsoft SQL Express.

    >System.Data.SqlClient.SqlException -- Could not allocate space for object 'dbo.XXX' in database 'SUSDB' because the 'PRIMARY' filegroup is full. Create disk space by deleting unneeded files, dropping objects in the filegroup, adding additional files to the filegroup, or setting autogrowth on for existing files in the filegroup.

2. Reaching over 1 million rows.

    >WARNING: Failed to upload events to the server with hr = 80244008

This will cause Windows clients to be unable to update, WSUS server to be unable to synchronize, and the WSUS graphical interface to lockup or timeout.

# Resolution
The tbEventInstance table in the SUSDB database can be safely truncated to restore functionality to WSUS.

    truncate table tbEventInstance

# References
* [Client computers do not report back to the Windows Software Update Services (WSUS) server](https://support.microsoft.com/en-us/topic/client-computers-do-not-report-back-to-the-windows-software-update-services-wsus-server-16a2656d-7645-3a02-3e82-1349eb74f6b2)
* [clean wsus events in SUSDB](https://docs.microsoft.com/en-us/answers/questions/238337/clean-wsus-events-in-susdb.html) - RitaHu-MSFT ACCEPTED ANSWER