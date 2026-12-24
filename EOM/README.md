# EOM

Desktop management application for an engineering consultancy office.

## Overview

EOM (Engineers Office Management) is a Windows desktop application that helps an engineering consultancy office manage engineering licenses, contracts, engineers, offices, technical studies, and related fees/receipts.

The application calculates license financial values across engineering specializations (civil, architecture, sanitary, electrical, mechanical, geography, topography, chemical, petro-geology), applies regional factors, minimum values, price slices, auditing factors, and organization deductions. It also tracks engineer office history and calculates annual engineer marks (study mark, fund mark, check mark) along with study ceilings.

Primary users are office administrators and engineers within the consultancy who need to register licenses/contracts, record payments and receipts, query engineer works, and print financial/study reports. The UI is localized for Arabic (RTL messages, Eastern Arabic numerals).

## Tech Stack

- **Platform:** Windows desktop (WPF)
- **Target framework:** .NET Framework 4.6.1 (`WinExe` output, Visual Studio 2012 solution)
- **Language:** C#
- **Data access:** SQL Server via ADO.NET (`System.Data.SqlClient`, direct `SqlConnection`/`SqlCommand`); no ORM
- **Connection source:** encrypted `configuration.cfg` file at runtime (`ConnectionInfo.cs` / `StringCipher`)
- **UI frameworks/libraries:**
  - WPF (`PresentationFramework`, `PresentationCore`, `WindowsBase`, `System.Xaml`)
  - `Microsoft.Xaml.Behaviors.Wpf` 1.1.19 (attached behaviors)
  - `System.Printing` + `ReachFramework` for printing/reporting (`DocumentPaginatorWrapper`)
- **Fonts:** FontAwesome (`fonts/fontawesome-webfont.ttf`)
- **Styling:** Custom WPF `ResourceDictionaries` (buttons, checkboxes, comboboxes, datagrids, expanders, listboxes, progress bars, sliders, textboxes, toggle buttons, tooltips)
- **Pattern:** RelayCommand-based view/command binding; separate `Business` (BL), `DataAccess` (DA), `Models`, `UI`/`PresentationUI`, `Converters`, `Helpers`, `CustomeControls`, `Programsettings`, `Enumerations`, `AttachedBehaviours`, `Base` folders
- **Build:** MSBuild / Visual Studio; `packages.config` (single NuGet package: `Microsoft.Xaml.Behaviors.Wpf`)

No third-party reporting, biometric (ZKTeco), or scanning (NAPS2) integrations are present in this repository.

## Key Modules & Features

- **Licenses** (`UILicenseManage`, `LicenseBL`, `LicensesDA`): register and manage engineering licenses, attached studies, license engineers (studier/auditor per specialization), financial totals, and calculations.
- **Contracts** (`UIContractsManage`, `ContractBL`, `ContractDA`): manage contracts, contract activities, and wage calculation.
- **Engineers** (`UIEngineereManage`, `EngineerBL`, `EngineersDA`): engineer records, office history, authentication, annual mark calculation (study/fund/check marks), ceilings, and works queries (`UIEngineereWorksQuery`).
- **Offices & Zones** (`officesDa`, `OfficeZonesDA`, `ConsultingOfficesDA`): consulting offices, office kinds, zones, administrative authorities.
- **Receipts / Payments** (`UIReceiptManage`, `UIReceiptQuery`, `ReceiptBL`, `ReceiptsDA`): record receipts for licenses and contract activities, payment types, receipt queries.
- **Studies & Price Slices** (`StudiesDA`, `StudyPriceSlicesDA`, `StudyAttachmentsDA`): technical studies, specialization-based price slices, attached study files.
- **Years & Settings** (`YearsDA`, `YearSpecializationParametersDA`, `Programsettings`): calculation year, mark calculation settings, standard messages, default auditors.
- **Screens/Windows:** `MainWindow`, `StartWindow`, `UpdateProgram`, dash (`UIDash`), selectors (`EngineereSelector`, `LicenseOwnerSelector`, `ContractOwnerSelector`, `StudySelector`, etc.), custom message box (`WpfMessageBox`), loading/notification UI.
- **Printing/Reports:** `DocumentPaginatorWrapper` for paginated printable reports with titles, page numbers, and footers; `ReportsGridStyle` for report grids.
- **Helpers:** Arabic numeral conversion, date difference, string cipher (connection credential encryption), document pagination, child-element lookup, number-to-text.

## Architecture / Structure

Single Visual Studio project (`EOM\EOM.csproj`) organized by concern:

```
EOM/
  App.xaml / App.xaml.cs            # Application entry point + unhandled exception handling
  StartWindow.xaml / .cs            # Startup / login window
  MainWindow.xaml / .cs             # Main shell window
  UpdateProgram.xaml / .cs          # Application update window
  WpfMessageBox.xaml / .cs          # Custom styled message box
  ConnectionInfo.cs                 # SQL Server connection handling (config.cfg based)
  
  Business/                         # Business logic layer (BL): ContractBL, LicenseBL, ReceiptBL, EngineerBL, validators, calculators
  DataAccess/                       # Data access layer (DA): ADO.NET SqlClient repository classes per entity
  Models/                           # Entity/POCO models (Licenses, Contracts, Engineers, Offices, Receipts, Studies, etc.)
  UI/                               # Main feature windows and user controls (manage/query screens, selectors)
  PresentationUI/                   # Receipt/financial presentation windows
  Presentation/                     # Presentation code-behind (PRSN files)
  UIModels/                         # UI support models (datagrid base, tab items, highlight text block)
  
  Converters/                       # WPF value converters (dates, totals, fees, groups, empty strings)
  Converters/                       # (continued)
  CustomeControls/                  # Custom WPF controls (Arc, adorner, ripple decorator)
  ResourceDictionaries/             # Theme/styles for buttons, checkboxes, grids, expanders, etc.
  Helpers/                          # Shared utilities (Arabic numerals, cipher, date math, printing wrapper)
  AttachedBehaviours/               # WPF attached behaviors (highlight text, cursor positioning)
  Base/                             # Base infrastructure (RelayCommand)
  Enumerations/                     # Enums (contract types, license kinds, specializations, office kinds, filters)
  Programsettings/                  # App settings (year, mark calculation, messages, auditors)
  Properties/                       # Assembly info, resources, settings
  Images/, fonts/                   # Static assets (FontAwesome, app icons)
```

Data flow: UI windows call `Business/*BL` classes, which use `DataAccess/*DA` classes to query SQL Server through `ConnectionInfo`. Settings and constants live in `Programsettings` and `Enumerations`.

## Getting Started

1. Open `EOM.sln` in Visual Studio 2012 or later (targets .NET Framework 4.6.1).
2. Restore/build the single NuGet dependency (`Microsoft.Xaml.Behaviors.Wpf`) listed in `packages.config`.
3. Provide a valid `configuration.cfg` next to the executable containing the encrypted SQL Server credentials expected by `ConnectionInfo.setconnectionstring()`.
4. Build and run in Debug or Release (`Any CPU`).

> No connection strings, passwords, or client names are stored in this repository. Configure `configuration.cfg` per your deployment environment before running.
