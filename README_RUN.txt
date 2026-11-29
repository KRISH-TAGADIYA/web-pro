HOW TO RUN (WEB_PRO)
1. Extract the zip fully (do NOT run from inside the zip). Open WEB_PRO.sln in Visual Studio 2019/2022.
   Make sure the folder you open contains Default.aspx and Web.config directly (not one folder deeper).
2. Close Visual Studio, delete the hidden ".vs" folder next to WEB_PRO.sln if it exists, reopen.
3. Build > Rebuild Solution. No NuGet packages are needed any more.
4. Create the database: open Database\TourTravelDB.sql in SSMS / SQL Server Object Explorer
   (localdb)\MSSQLLocalDB and run it once.
5. Press F5 (IIS Express). It opens https://localhost:44377/Public/Home.aspx.
   If the browser asks to trust the IIS Express certificate, click Yes.
