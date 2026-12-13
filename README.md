# Bank Management System

A beginner-friendly ASP.NET Core MVC banking demo built with C#, Entity Framework Core and SQL Server.

## Features
- Customer registration and login
- Session-based customer dashboard
- Account number generation
- Deposit and withdrawal
- Transfer between customer accounts
- Transaction history
- Responsive Bootstrap interface

## Requirements
- Visual Studio 2022
- .NET 8 SDK
- SQL Server LocalDB (or SQL Server instance)

## Run in Visual Studio
1. Extract the ZIP file.
2. Open `BankManagementSystem.csproj` in Visual Studio 2022.
3. Check `appsettings.json` and update `DefaultConnection` if your SQL Server instance differs.
4. Open **Tools > NuGet Package Manager > Package Manager Console**.
5. Run:
   ```powershell
   Add-Migration InitialCreate
   Update-Database
   ```
6. Press **F5** to run.

Alternatively, from the project folder:
```bash
dotnet restore
dotnet tool install --global dotnet-ef
dotnet ef migrations add InitialCreate
dotnet ef database update
dotnet run
```

## Database
The Entity Framework migration creates the database from the models. A reference SQL schema is included in `database/BankManagementDB.sql`.

## Important security note
This is an educational portfolio project, not production banking software. The sample uses a basic SHA-256 password hash to keep the code easy to follow. For real applications, replace it with ASP.NET Core Identity or a dedicated password-hashing algorithm, add CSRF-safe logout, rate limiting, audit controls, authorization policies, concurrency protection, and proper transactional handling.

## Project structure
- `Controllers/` — MVC controllers
- `Models/` — customer, transaction and view models
- `Data/` — Entity Framework database context
- `Views/` — Razor pages
- `wwwroot/` — CSS and static assets
- `database/` — SQL schema
