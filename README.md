# CoreDB
A core library for database administration

## SQLite example

The [.NET Standard 2.0 SQLite provider](Core.DB.SQLite/) opens a database with `SQLiteServer.FromPath(fileName)`. See [the database test](Core.DB.Test/DBUnitTests.cs) for a temporary-file example.

Build with `dotnet build Core.DB.SQLite/Core.DB.SQLite.csproj`. The separate integration tests target .NET Core 3.1 and require the SQLite native libraries for your platform.
