# VenoPOS

VenoPOS is an offline desktop point-of-sale and inventory management application for retail businesses. Built with **WPF** on **.NET Framework 4.5** and backed by **SQL Server** using **Entity Framework 6** (Code First).

## Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | .NET Framework 4.5 (`TargetFrameworkVersion v4.5`) |
| UI | WPF (Windows Presentation Foundation), XAML |
| Application type | `WinExe` (Windows desktop), Any CPU |
| Database | SQL Server (`System.Data.SqlClient`) |
| ORM / Data access | Entity Framework 6.4.4 (Code First, migrations) |
| Authentication | BCrypt.Net 0.1.0 (password hashing) |
| PDF generation | iTextSharp 5.5.13.3 (receipts & reports) |
| Excel export | EPPlus 4.5.3.3 |
| Cryptography | BouncyCastle 1.8.9 |
| IDE | Visual Studio 2019 (solution format v16) |

**Key NuGet packages** (see `packages.config`):
- `EntityFramework 6.4.4`
- `BCrypt.Net 0.1.0`
- `BouncyCastle 1.8.9`
- `EPPlus 4.5.3.3`
- `iTextSharp 5.5.13.3`

## Key Features

Features below reflect what is implemented in the codebase:

- **POS checkout** (`POSView` / `POSViewModel`): product catalog with category filtering and search, barcode scanning, cart with quantity adjustment, multi-unit pricing (Unit1/Unit2), tax calculation, multi-currency conversion, warehouse selection, receipt printing, and POS bill history.
- **Sales & purchase bills** (`BillView`, `BillListView`): create sales/purchase invoices (cash or credit), returns (sales return, purchase return), stock in/out and stock transfer bills, view existing bills, void bills with reason, and export bills to PDF.
- **Inventory & stock management**: products with barcodes, categories, units with conversion factors, warehouses, stock balances, stock movements, and low-stock alerts on the dashboard. Costing services (FIFO, average costing) are included.
- **Customers & suppliers** (`ClientEditView`): client/supplier master data with customer/supplier accounts.
- **Reporting** (`Views/Reports`, `Services/ReportingService`): sales report, purchase report, profit & loss report, stock movement report, client balance report, and client transaction detail report. Export to PDF (iTextSharp) and Excel (EPPlus).
- **Users, roles & permissions** (`UserManagementView`, `ChangePasswordWindow`): user accounts with BCrypt-hashed passwords, roles, granular permissions, and password change. Login authenticates against SQL Server and loads user permissions.
- **Company settings** (`CompanyInfoView`, `SystemSettingsView`): company information, default currency, and related system settings.
- **Database connection UI** (`DBConnectionSetting`): configure the SQL Server connection string from within the app.
- **Shell** (`MainWindow`): tabbed interface with permission-gated menu items and a welcome/dashboard screen.
- **Localization/fonts**: Arabic-ready UI using the Cairo font family; RTL-oriented PDF/receipt output.

## Project Structure

```
VenoPOS/
├── VenoPOS.sln                 # Visual Studio solution (single project)
├── README.md
├── .gitignore
├── packages/                   # NuGet packages (restored locally)
└── VenoPOS/                    # Project folder
    ├── App.xaml / App.xaml.cs              # Application entry point (starts at LoginWindow)
    ├── MainWindow.xaml / MainWindow.xaml.cs# Main shell with tabbed navigation
    ├── LoginWindow.xaml / LoginWindow.xaml.cs# Login + DB connection settings
    ├── Views/                              # XAML views (+ code-behind)
    │   ├── POSView.xaml                    # Point-of-sale checkout
    │   ├── BillView.xaml / BillListView.xaml# Bills and bill lists
    │   ├── ProductEditView.xaml            # Products
    │   ├── ClientEditView.xaml             # Clients / suppliers
    │   ├── CategoryEditView.xaml           # Categories
    │   ├── UnitEditView.xaml               # Units of measure
    │   ├── WarehouseEditView.xaml          # Warehouses
    │   ├── CurrencyEditView.xaml           # Currencies
    │   ├── CompanyInfoView.xaml            # Company info
    │   ├── UserManagementView.xaml         # Users / roles / permissions
    │   ├── ChangePasswordWindow.xaml       # Change password
    │   ├── PaymentManagementView.xaml      # Payments
    │   ├── SystemSettingsView.xaml         # System settings
    │   ├── DashboardView.xaml              # Dashboard with stats & alerts
    │   ├── WelcomeView.xaml                # Welcome screen
    │   ├── DBConnectionSetting.xaml        # Connection string editor
    │   └── Reports/                        # Report views (sales, purchase, P&L, stock movement, client balance, client transactions, currency balance summary)
    ├── ViewModels/                         # MVVM view models (+ Reports/)
    │   ├── BaseViewModel.cs, RelayCommand.cs, AsyncRelayCommand.cs
    │   ├── POSViewModel.cs, BillViewModel.cs, DashboardViewModel.cs, ...
    │   └── Reports/                        # Report view models
    ├── Models/                             # EF Code First entities + AppDbContext
    │   ├── AppDbContext.cs, User.cs, Role.cs, Permission.cs,
    │   │   Product.cs, Category.cs, Unit.cs, Warehouse.cs, Client.cs,
    │   │   BillHeader.cs, BillDetail.cs, StockBalance.cs, StockMovement.cs, ...
    ├── Dtos/                               # Data transfer objects (+ Reports/)
    ├── Services/                           # Business services
    │   ├── BillService.cs, ReportingService.cs, BillPdfService.cs,
    │   │   ReceiptPrinter.cs, FIFOCostingService.cs, AverageCostingService.cs, ...
    ├── Repositories/                       # Generic + specific repositories (EF)
    ├── Migrations/                         # EF Code First migrations
    ├── Converters/                         # WPF value converters
    ├── Helpers/                            # Logging, PDF, permissions, images, messages, ...
    ├── Enums/                              # BillType, PaymentMethod, PaymentStatus, ...
    ├── Themes/                             # XAML resource dictionaries (styles, colors)
    ├── Fonts/                              # Cairo font
    ├── Resources/                          # App resources (e.g. no-product.png)
    ├── Properties/                         # AssemblyInfo, settings, resources
    ├── App.config                          # Connection string + EF config
    └── packages.config                     # NuGet package list
```

## Setup & Local Run

### Prerequisites

- **Windows** operating system
- **Visual Studio 2019** (or later) with the **.NET Framework 4.5** targeting pack / WPF workload
- **SQL Server** (Express, Developer, or Standard) — local or remote instance
- NuGet package restore (the `packages/` folder is included, or restore via Visual Studio)

### 1. Open the solution

Clone or copy the repository, then open `VenoPOS.sln` in Visual Studio. The solution contains a single project: `VenoPOS\VenoPOS.csproj`.

### 2. Configure the connection string

Edit `VenoPOS\VenoPOS\App.config`. Locate the `VenoDbConnectionString` entry under `<connectionStrings>` and update it for your environment. Use placeholders appropriate to your setup:

```xml
<add name="VenoDbConnectionString" 
     connectionString="Data Source=YOUR_SERVER\INSTANCE;Initial Catalog=VenoPOS_Db;Integrated Security=True;TrustServerCertificate=True;MultipleActiveResultSets=True;" 
     providerName="System.Data.SqlClient" />
```

For SQL Server authentication instead of Windows integrated security, replace `Integrated Security=True` with `User ID=YOUR_USER;Password=YOUR_PASSWORD;`.

Do not commit real passwords or connection strings to version control.

### 3. Database setup

The project uses **Entity Framework 6 Code First** with migrations in the `Migrations/` folder.

- Option A: Let EF initialize/migrate the database on first run (context initializer configured in `Migrations\Configuration.cs`).
- Option B: Open the **Package Manager Console** in Visual Studio, select the `VenoPOS` project, and run:
  ```
  Update-Database
  ```
  to apply all pending migrations to the target database.

Ensure the login/account used in the connection string has permission to create the database/tables, or pre-create an empty `VenoPOS_Db` database.

### 4. Build and run

- Select **Debug** or **Release** and **Any CPU**.
- Build the solution (`Ctrl+Shift+B`).
- Press **F5** (or click Start) to launch. The app opens at `LoginWindow`; authenticate with a user created in the database, then the `MainWindow` shell appears.

> The app stores error logs locally (e.g., `VenoPOS_Error_Log.txt` on the desktop) and uses the Cairo font bundled under `Fonts/`.
