## Generate Logs for AGDiag to Analyze

In order to diagnose an availability group RESOLVING or failover event, use TSS to collect logs on the SQL Server instance that was in the primary role at the time of the event. 

To create the TSS logs on the SQL Server, download TSS from the following URL:

   ```DOS
   https://aka.ms/getTSS
   ```

![ 1 Download TSS](https://github.com/microsoft/agdiag/blob/main/Generate%20Logs%20For%20AGDiag%20to%20Analyze/1%20DownloadTSS.png)


![ 2 Download TSS](https://github.com/microsoft/agdiag/blob/main/Generate%20Logs%20For%20AGDiag%20to%20Analyze/2%20DownloadTSS.png)


![ 3 From elevated command line, run TSS SDP:SQLBase](https://github.com/microsoft/agdiag/blob/main/Generate%20Logs%20For%20AGDiag%20to%20Analyze/3%20RunTSSToCollectLogsOnSQLServer.png)