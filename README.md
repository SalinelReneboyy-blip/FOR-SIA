# FOR-SIA: Library Management System

Desktop na Library Management System na ginawa gamit ang C# at Windows Forms sa .NET 8, may SQLite database. May tatlong antas ng user: **Admin**, **Librarian**, at **User**.

## Features

- **Login** na may role-based access (Admin, Librarian, User)
- **Dashboard** na may buod ng books, members, borrowed, at overdue
- **Books Catalog**: pag-add, pag-edit, at pag-browse ng mga libro
- **Borrow & Return**: pag-issue at pag-return ng libro, may kasamang due date at fine
- **Members**: pamamahala ng mga miyembro ng library
- **Transactions**: history ng lahat ng borrow at return
- **User Management**: pamamahala ng system accounts (Admin lang)
- **Reports**: pag-export ng reports

## Requirements

- Windows 10 o 11 (ang project ay Windows Forms, kaya hindi ito tatakbo sa macOS o Linux)
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Visual Studio 2022 (opsyonal, pero mas madali)

## Setup

1. I-clone ang repo:
   ```bash
   git clone https://github.com/SalinelReneboyy-blip/FOR-SIA.git
   ```
2. Buksan ang `LibraryManagementSystem.sln` sa Visual Studio 2022.
3. Hintayin na ma-restore ang NuGet packages (`Microsoft.Data.Sqlite`).
4. Pindutin ang **Run** (F5).

Kapag walang `library.db` o walang laman ang database, awtomatikong gagawin ng app ang database mula sa `schema.sql` at maglalagay ng sample data.

## Default Accounts

Galing ito sa sample data sa `schema.sql`. Palitan ang mga password bago gamitin sa totoong setup.

| Username    | Password  | Role      |
|-------------|-----------|-----------|
| `admin`     | `admin123`| Admin     |
| `librarian` | `lib123`  | Librarian |
| `user`      | `user123` | User      |

## Project Structure

- `Program.cs`: entry point ng app at initialization ng database
- `Data/`: `Database.cs` (SQLite connection at seeding) at `schema.sql` (tables at sample data)
- `Database/`: lokasyon ng `library.db`
- `Models/`: data models (`Models.cs`)
- `Security/`: `Access.cs` (role permissions) at `Session.cs` (kasalukuyang naka-login)
- `Services/`: `ReportExporter.cs` para sa pag-export ng reports
- `UI/Forms/`: login at main form, may hiwalay na file para sa Books, Members, Users, Borrow & Return, at History
- `UI/Controls/`: custom controls (cards, section boxes, icons)
- `UI/Theme/`: color at style settings
- `Resources/`: images na ginagamit sa app
- `TableImages/`: screenshots at flowchart ng system

## Documentation

- `LibraryManagementSystem_Flowcharts.drawio`: flowcharts ng bawat form
- `LibraryManagementSystem_SystemOverview_Flowcharts.drawio`: pangkalahatang overview ng system
- `TableImages/`: PNG exports ng mga flowchart at control reference