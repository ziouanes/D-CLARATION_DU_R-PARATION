# Déclaration de Réparation (Vehicle Repair Requests)

A Windows desktop application for managing a vehicle fleet's repair requests and anticipating oil changes (vidange). Users record repair requests with their list of repairs, print them as "Demande de Réparation" forms, and get notified when a vehicle is close to its next oil change. The interface is in French and built with DevExpress WinForms.

## Features

- **Vehicles**: register vehicles (brand and registration number)
- **Repair requests** ("Demande de Réparation")
  - Number, requester name, vehicle, fuel type, mileage, request date
  - A list of repair descriptions added line by line
  - Create, edit and delete requests from the main grid (right-click menu)
- **Printable request form** (DevExpress XtraReports) with vehicle details, mileage and the repair descriptions, with print preview and export from the preview window
- **Oil change anticipation**
  - For each vehicle, the latest recorded mileage is compared with the mileage of the last oil change
  - A percentage ("Taux") is computed against a 10,000 km interval and shown in the "Anticipation" view
  - When a repair request contains an oil change, the vehicle's reference mileage and date are reset
  - A timer refreshes the data and shows a toast notification when a vehicle reaches 95% or more
- Runs in the system tray: closing the window minimizes it to a notification icon
- Shortcuts to the related fuel register and repair invoice applications

## Tech Stack

- C# / .NET Framework 4.5.2 (Windows Forms)
- DevExpress WinForms 20.1 (Ribbon, Grid, Editors, XtraReports, Toast Notifications)
- ADO.NET (`System.Data.SqlClient`)
- Microsoft SQL Server (tables, triggers)
- A DevExpress XPO / WCF Data Service project scaffold (`DÉCLARATION_DU_RÉPARATION`)

## Project Structure

```
DÉCLARATION_DU_RÉPARATION.sln
DXApplication1/                  # Desktop application
├── Program.cs                   # Entry point and database connection
├── Form1.cs                     # Main window: Anticipation and Demandes views, alerts, tray icon
├── add_new.cs                   # Create / edit a repair request
├── VEHECULES.cs                 # Vehicle registration
├── Report_declaration.cs        # Repair request report
├── printfrm.cs                  # Report preview window
├── Reaparation.cs, Anticipation.cs, Véhicules.cs, description.cs   # Data classes
└── Resources/
    ├── vidange.sql              # SQL triggers and queries for oil change tracking
    └── VIDANGE2.sql             # Queries for the anticipation view
DÉCLARATION_DU_RÉPARATION/       # XPO-based WCF Data Service scaffold
```

## Getting Started

### Prerequisites

- Windows with Visual Studio
- .NET Framework 4.5.2
- DevExpress WinForms 20.1 (licensed)
- Microsoft SQL Server with the application tables (`vehicules`, `Reaparation`, `descriptions`, `odm`, `NOUVEAU`). The triggers and queries used for oil change tracking are in `DXApplication1/Resources/*.sql`; the table creation script is not included.

### Build and run

1. Open `DÉCLARATION_DU_RÉPARATION.sln` in Visual Studio.
2. In `DXApplication1`, copy `DXApplication1/connectionStrings.example.config` to `DXApplication1/connectionStrings.config` and put your own SQL Server server, database and credentials in it. `connectionStrings.config` is ignored by git, so the password stays on your machine.
3. Run the triggers from `DXApplication1/Resources/vidange.sql` and `VIDANGE2.sql` on your database.
4. Set `DXApplication1` as the startup project, then build and run.

## Usage

1. Add your vehicles from the **Vehicules** button.
2. Click **ajouter une Demande** to create a repair request, add the repair descriptions to the list and save.
3. Right-click a request in the **Demandes** view to edit, delete or print it.
4. Open the **Anticipation** view to see how close each vehicle is to its next oil change.
