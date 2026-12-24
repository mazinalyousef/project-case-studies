# Sales System

A Windows desktop management system for retail and wholesale businesses. It combines item and stock control with customer/supplier and account management, sales and purchase invoicing with returns, journal-style bonds, installment plans and collections, financial/operational reports, and role-based users. The interface is Arabic-first and right-to-left, and item records can carry English titles as well.

## Overview

**Business problem:** Inventory, sales, purchases, receivables/payables, and installment collections are often managed in spreadsheets or disconnected tools, making stock levels, customer/supplier balances, and profitability difficult to track. This system centralizes them in one transactional application with multiple stores, multiple currencies, and auditable record states.

**Who uses it:** Business owners/managers, sales and purchase staff, warehouse/inventory staff, finance/accounting staff, and system administrators.

The application is a single Windows WPF client that connects to Microsoft SQL Server. It supports per-store stock, multiple price tiers and currencies, installment plans linked to customers/bills, and permission-based access for every screen and operation.

## Tech Stack

- **Platform:** C# / .NET Framework 4.5, WPF (Windows desktop, AnyCPU, WinExe).
- **UI:** WPF/XAML with an Arabic RTL layout, custom controls, and converters. Most screen logic is code-behind; Fody/PropertyChanged.Fody provides INotifyPropertyChanged weaving. It is not a full MVVM command framework.
- **Database:** Microsoft SQL Server. Entity Framework 6.4.4 (`SalesDBContext`, DbSets, transactions) for CRUD, plus ADO.NET/SqlCommand for complex queries and report data. The default configuration points to a local SQL Server instance; the connection is configurable in the app (Windows or SQL authentication). The connection string in `App.config` is intentionally not reproduced here.
- **Reports/print/export:** Native WPF report screens (no RDLC/ReportViewer/Crystal/FastReport). iTextSharp generates Arabic/RTL PDFs; Microsoft Office Interop Excel creates .xlsx files; System.Drawing.Printing handles printing/preview.
- **Integrations:** Microsoft.SqlServer.SqlManagementObjects (SMO) for SQL Server backup/restore and database maintenance; System.Management for hardware fingerprinting used by activation; PeanutButter.Toast for toast notifications. No ZKTeco, NAPS2, biometric scanner, POS, or other hardware integrations were found in the source.
- **Supporting libraries:** Fody 6.6.4, PropertyChanged.Fody 4.1.0, FontAwesome.WPF 4.7, and the local iTextSharp/PeanutButter.Toast assemblies. `packages.config` also declares Newtonsoft.Json 10.0.1 and WPFNotification 1.1; the current source does not appear to use them.
- **Packaging:** `SalesSetup1` Visual Studio installer project, producing an MSI/setup.exe.

## Key Modules & Features

- **Dashboard** — configurable shortcut tiles for items, customers, receipts, expenses, purchase/sale bills, and the account report, controlled by application settings.
- **Items and inventory master data** — item records with Arabic/English titles, group, company, unit/filling, cost-calculation method, buy/sell currency, normal/whole/special sale prices, barcodes, expiration rules, minimum/maximum/safe stock, slow-moving flag, sales target, and average/last purchase cost. Stock is tracked per store; item creation/update includes validation and price/profit calculations.
- **Stock operations** — initial balance, stock in, stock out, inter-store transfers, damaged goods, inventory settlement, and quantity issues/adjustments. Each operation updates per-store quantities and records stock movements.
- **Accounts** — customers, suppliers, cash customers, capital/funds/safes, discount granted/earned, expenses, revenue/profit, sponsors/guarantors, and staff salaries. Records include contacts/addresses and currency balances that are maintained through movements.
- **Sales and purchases** — sale/purchase invoices and return invoices with multi-line items, quantities, buy/sale prices, fixed/percentage discounts, currency/exchange rates, paid/remaining amounts, store, account, optional installments, and notes. Documents can be printed and exported.
- **Bonds (journal entries)** — receipt, payment/disbursement, transfer, and exchange bonds between two accounts, with amounts, currencies, discounts, notes, and written numbers. They post as movements and account balances.
- **Installments and payments** — installment plans linked to a customer/account and optionally a bill, with sponsor/guarantor, first payment, total, installment type, number/amount of payments, first payment date, and notes. Payments can be recorded/settled with payment states; balances and remaining amounts are tracked.
- **Users and permissions** — user accounts with basic data and permission flags; login with encrypted passwords, password change, last-user memory, and per-operation permission checks.
- **Activation and administration** — registration/activation tied to a hardware fingerprint and registration key, with activation/expiration and feature-limited builds; database connection settings; SQL backup/restore and internal database maintenance tools; company, financial, and default-value settings, with print layout configurable per report.
- **Reports** — account statement; account balances; bonds report; trading report; sales/purchase invoice report; sales/purchase summary; profit & expenses; profit by bills/lists; customer profit; item profit; item movement; slow-moving items; sales target; max/min stock; expiry/near-expiry; most/least sold; deleted/modified items, accounts, bills, and bonds; stock in/out; and stock transfers. Report screens provide filters, preview, printing, PDF export, and Excel export.

## Architecture / Structure

- **Solution:** `SalesSystem.sln` contains the WPF application and the `SalesSetup1` installer project.
- **SalesSystem/** — the WPF executable.
  - `UI/` — operational windows and dialogs: items, accounts, stores, groups, companies, fillings, bills, bonds, installments, payments, users, settings, backup/restore, activation, database connection, change password, and shared dialogs.
  - `PresentationUI/` — report screens with filters, preview, and print/PDF/Excel actions.
  - `Presentation/` — report data/query classes used by those screens (accounts, bills, bonds, items, profit).
  - `BusinessLogic/` — domain rules: `BillBL`, `BondsBL`, `InstallmentBL`, and `ItemsBL` (document posting, stock recalculation, pricing/profit, and installment calculations).
  - `DataAccess/` — per-entity data-access classes plus EF6 context usage; EF6 CRUD/transactions and raw SQL for complex queries.
  - `Models/` — entities and `SalesDBContext` (accounts, bills/bill items, bonds, companies, fillings, groups, items/barcodes/expirations/movements/quantities, installments, payments, users/permissions, settings).
  - `Helpers/` — PDF/Excel export, printing, configuration, encryption, hardware fingerprint, number-to-text, Arabic conversion, email validation, and utilities.
  - `GlobalData/` — runtime settings (license/activation state, logged user, currencies, default accounts) and global lookup lists.
  - `Converters/`, `CustomeControls/`, `ExtensionMethods/`, `ResourceDictionaries/`, `Fonts/`, `Icons/`, `Properties/` — XAML infrastructure, custom controls, and resources.
  - `ModelsTest/` — entity copies; no automated test project is present.
  - `App.config` — application/print settings and the SQL connection string (not reproduced here); `packages.config` — NuGet package list.
- **Data flow:** UI code-behind → BusinessLogic (validation/domain rules) → DataAccess (EF6/ADO.NET, transactions) → SQL Server. Reports reuse the same schema through `Presentation`/DataAccess and render in `PresentationUI`.
- **Note:** The solution is layered but not a full MVVM/framework architecture; much UI behavior is implemented in code-behind. EF migrations and SQL schema scripts are not included in the repository, so the database/schema must be deployed separately.
