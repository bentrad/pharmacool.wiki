**SQL INSTANCE DETAILS:**

* SQL Server Name:   pharmacool.database.windows.net
* SQL Server ID:     191.238.66.109
* Database name:     pcdb
* UserID:            pharma
* Password:          pineapplepizza1!


**Instructions to Access the DB in Visual Studio 2017:**
1. Provide Simon with your IP address wait for confirmation you have been white-listed (see explanation below).
2. Open the “Server Explorer” panel in VS
3. Select “Add SQL server”
4. Choose Azure
5. Populate the server name:  pharmacool.database.windows.net
6. Authentication: SQL Server Authentication
7. User Name: pharma
8. Password: pineapplepizza1!
9. Database Name: pcdb
10. Connect

***

**IP WHITELISTING:**

To access the server Simon will need to whitelist the IP address range from where you will access the DB.
Send Simon any IP addresses you will be accessing the server from and await confirmation before attempting to connect.

***


This is a helpful link which explains how to connect to and query an Azure SQL database using C# inside Visual Studio:

https://docs.microsoft.com/en-us/azure/sql-database/sql-database-connect-query-dotnet-core#insert-code-to-query-sql-database
