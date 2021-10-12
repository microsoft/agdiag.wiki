
### In order to diagnose an availability group RESOLVING or failover event, use TSS to collect logs on the SQL Server instance that was in the primary role at the time of the event. 

### To create the TSS logs on the SQL Server, download TSS from the following URL to the SQL Server instance that hosted the availability group primary replica at the time of the health issue:

   ```DOS
   https://aka.ms/getTSS
   ```


![ 1 Download TSS](https://github.com/microsoft/agdiag/blob/main/Generate%20Logs%20For%20AGDiag%20to%20Analyze/1%20DownloadTSS.png)

### Click Save As to save the zipped binaries to a folder

![ 2 Download TSS](https://github.com/microsoft/agdiag/blob/main/Generate%20Logs%20For%20AGDiag%20to%20Analyze/2%20DownloadTSS.png)

### From elevated command line, change directory to TSS folder where files were saved/extracted and run 'TSS SDP:SQLBase' and respond to the prompts:

![ 3 From elevated command line, run TSS SDP:SQLBase](https://github.com/microsoft/agdiag/blob/main/Generate%20Logs%20For%20AGDiag%20to%20Analyze/3%20RunTSSToCollectLogsOnSQLServer.png)