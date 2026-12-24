# berfin-transport

## 1. Project Overview

**berfin-transport** is a private, full-stack transport & logistics billing management system. It digitizes the end-to-end operations of a transport company that handles passenger travel (air/land), freight, money transfers, currency exchange, and custom expenses. The system tracks transport bills, travel bill items, payments/receipts, account ledgers, currency exchange, and customer/company reports, with role-based permissions and multi-currency support.

**Primary users / roles**
- Administrators – manage users, permissions, master data (countries, cities, currencies, account types, transport types, payment methods, statuses).
- Office users – create/edit transport & travel bills, receive payments, record expenses, perform currency exchange, manage accounts.
- Customers / companies – queried for balances, statements, and PDF reports.

**Core purpose:** Replace manual paper-based billing with a centralized, auditable web application that supports transport bills, payments, account movements, currency exchange, and printable receipts/reports.

## 2. Tech Stack & Architecture

**Backend (`API/`)**
- .NET 6.0 (ASP.NET Core Web API)
- Entity Framework Core 6.0.25 (SQL Server provider)
- ASP.NET Core Identity (Identity.EntityFrameworkCore 6.0.25)
- JWT Bearer authentication (Microsoft.AspNetCore.Authentication.JwtBearer 6.0.25)
- AutoMapper 12.0.1
- DinkToPdf 1.0.8 (PDF generation)
- NETCore.MailKit 2.1.0 (email)
- Swashbuckle (Swagger) 6.5.0
- Pattern: layered API – Controllers → Services → Repositories → UnitOfWork → DbContext (repository pattern with Unit of Work).

**Frontend (`UI/`)**
- Angular 15.2 (CLI 15.2.0, TypeScript 4.9.4)
- Angular Material 15.2 + CDK, Moment adapter
- @auth0/angular-jwt 5.2.0, @microsoft/signalr 8.0.0
- ngx-toastr, ngx-spinner, ngx-print, jsbarcode, ngx-barcode6, angularx-qrcode
- RxJS 7.8, Zone.js 0.12

**Database:** Microsoft SQL Server (EF Core migrations in `API/Migrations`).

**Authentication:** JWT-based (issuer/audience/secret in appsettings), plus token-expiration middleware.

## 3. Core Modules & Features

**Backend controllers/endpoints**
- `Accounts` – account CRUD, balances, movements.
- `Admin` – admin/master-data operations.
- `CurrencyExchangeBill` – currency exchange bills.
- `CustomeExpense` / `CustomeExpensePayment` – custom expense bills & payments.
- `ExchangeBill` – exchange bills.
- `Managemet` – management/reporting endpoints.
- `TransferReceiveBill` – transfer/receive money bills.
- `TransportBill` – transport bills (create/edit/view/print).
- `TransportBillPayment` – payments against transport bills.
- `TransportBillStatus` – bill status tracking.
- `UniqStatus` – unique status management.
- `Users` – registration, login, password change, permissions.

**Frontend screens (Angular)**
- Auth: login, change password.
- Accounts: list/view/edit, account movements query, container.
- Transport bills: basic info, edit, list, select, receipt, policy receipt, print container.
- Travel bills: edit, list, receipt.
- Payments: transport bill payment edit/list/receipt.
- Status: transport bill status edit.
- Exchange: currency exchange bill edit/list, exchange bill edit/list/select.
- Transfer: transfer-receive edit/list.
- Custom expenses: expense edit/list/select, payment edit/list.
- Master data: country, currency, local cities, transport types, passport types, etc.
- Reports: company query, customers query, account-movement query, unique-status management.
- Users management.

**Cross-cutting:** PDF generation (DinkToPdf), email (MailKit), pagination, exception middleware, AutoMapper profiles.

## 4. Database Schema / Domain Entities

Key entities (from `API/Entities` & `DataContext`):
- **User**, **UserPermission**, **PermissionDefinition** – identity & RBAC.
- **Account**, **AccountType**, **AccountBalance**, **AccountMovement** – ledger.
- **TransportBill**, **TransportBillItem**, **TransportBillPayment**, **TransportBillStatus**, **TransportBillStatusTravelBillItem**, **TransportBillBaseType**, **TransportType** – transport billing.
- **TravelBillItem** – travel line items.
- **TransferReceiveBill** – money transfer/receipt.
- **ExchangeBill**, **CurrencyExchangeBill** – currency exchange.
- **CustomeExpenseBill**, **CustomeExpensePaymentBill**, **CustomeExpenseTravelBillItem** – custom expenses.
- **GeneralBill**, **BillType**, **BillStatus** – generic billing.
- **Currency**, **CurrencyEntry**, **PaymentMethod**, **PaymentMethodPayType**, **PaymentReceipt**, **PaymentReceiptCurrencyEntry** – payments & currencies.
- **Country**, **LocalCity**, **PassportType** – master data.
- **ReportsSetting**, **ReportsSettingContact**, **UniqueStatus** – reporting & statuses.

Relationships: Transport bills contain items & payments and link to statuses; accounts hold balances/movements; payments link to receipts & currency entries; users hold permissions; bills reference currencies, payment methods, countries/cities.

## 5. Project Structure

```
Bervin/
├── DRGAPP.sln
├── package.json            # root (Angular 15 scaffold)
├── angular.json
├── API/                    # ASP.NET Core backend
│   ├── API.csproj
│   ├── Controllers/
│   ├── Data/               # DbContext
│   ├── Entities/
│   ├── DTOS/
│   ├── Services/           # business logic + interfaces
│   ├── Repositories/       # data access + UnitOfWork
│   ├── Migrations/
│   ├── Helpers/, Middleware/, Extensions/, Utility/, Enumerations/
│   ├── wwwroot/            # static assets (fonts/icons)
│   └── appsettings*.json
└── UI/                     # Angular frontend
    ├── package.json
    └── src/app/            # feature components + _services/_models/_guards
```

## 6. Configuration & Running Locally

**Prerequisites:** .NET 6 SDK, Node.js (compatible with Angular 15), SQL Server, EF Core CLI.

**Database**
1. Update `API/appsettings.Development.json` connection string (placeholder): `Server=YOUR_SERVER;Database=BervinTransportDB;Trusted_Connection=True;` or SQL auth with credentials placeholder.
2. Apply migrations:
   ```
   cd API
   dotnet ef database update
   ```

**Backend**
```
cd API
dotnet restore
dotnet run
```
API runs at http://localhost:5000 (Swagger at /swagger). Configure JWT secret & email settings via appsettings (use placeholders; do not commit real secrets).

**Frontend**
```
cd UI
npm install
npm start
```
UI runs at http://localhost:4200. Ensure API base URL in `UI/src/environments` matches backend.

**Email/PDF:** Configure SMTP credentials in appsettings (placeholder values). DinkToPdf requires native libwkhtmltox available on the host.
