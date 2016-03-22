1. Download and install Microsoft Visual Studio 2015 from https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx
2. Download and install Microsoft SQL Server 2014 and Microsoft SQL Server 2014 Management Studio from https://www.microsoft.com/en-US/download/details.aspx?id=42299
3. Open Microsoft SQL Server 2014 Management Studio and create "SST" database
4. From SST\SST.Database open in Microsoft SQL Server 2014 Management Studio files: create.sql, procs.sql, insert.sql
5. Execute files by next order: create.sql, procs.sql, insert.sql
6. Open SST\SST.sln using Microsoft Visual Studio 2015
7. Open App.config in SST.DesktopUI project
8. Write in App.config section:
* If you use SQL Server Authentication: `<add name="SSTDb" connectionString="Server=[server name];Database=SST;User Id=[login];Password=[password]"/>` 
* If you use Windows Authentication: `<add name="SSTDb" connectionString="Server=[server name];Database=SST;Trusted_Connection=True"/>`
9. In Solution Explorer find SST.DesktopUI project -> Context menu -> Set as StartUp Project
10. Press "F5".