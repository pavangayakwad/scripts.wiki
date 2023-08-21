1. Install following dependencies from NuGet

* Microsoft.EntityFrameworkCore.SqlServer
* Microsoft.EntityFrameworkCore.Tools

2. Run following command from Nuget terminal :- VS Menu ->  Tools -> NuGet Package Manager -> Package Manager Console

`Scaffold-DbContext "Data Source=<server_ip>;Initial Catalog=<database_name>;Persist Security Info=False;User ID=<user_name>;Password=<password>;pooling=true;max pool size=1000;TrustServerCertificate=True" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models`

3. Done!