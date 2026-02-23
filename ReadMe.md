# Camp Booking

Camp Booking is a full-stack web application for discovering camps, making reservations, and managing bookings.

It includes:
- **Angular** frontend (`CampUI`)
- **ASP.NET Core Web API** backend (`CampAPI`)
- **SQL Server** database (`CampDb`)

## Repository Structure

```text
Camp-Booking/
├── CampAPI/                # .NET solution (API + business/data layers)
│   ├── CampAPI/            # ASP.NET Core API project
│   ├── Business Logic/     # Repository interfaces and implementations
│   └── Data Access/        # EF Core DbContext, entities, migrations
├── CampUI/                 # Angular frontend
├── ScreenShots/            # UI screenshots
├── CampDb.bacpac           # SQL Server bacpac backup
└── ReadMe.md
```

## Tech Stack

- **Frontend:** Angular
- **Backend:** ASP.NET Core Web API
- **Database:** SQL Server
- **ORM:** Entity Framework Core

## Prerequisites

Before running the project, install:

- **.NET SDK** (compatible with the solution)
- **Node.js + npm**
- **Angular CLI** (`npm install -g @angular/cli`)
- **SQL Server** + SSMS (or equivalent tooling)
- **IIS Express / IIS** (if you prefer IIS hosting workflow)

## Setup Instructions

## 1) Clone the repository

```bash
git clone <your-repo-url>
cd Camp-Booking
```

## 2) Restore the database

1. Open SQL Server Management Studio.
2. Import `CampDb.bacpac` into your SQL Server instance.
3. Ensure database name is `CampDb` (or update connection string accordingly).

## 3) Configure backend connection string

Update `CampAPI/CampAPI/appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=<YOUR_SERVER>;Database=CampDb;Trusted_Connection=True;MultipleActiveResultSets=True"
  }
}
```

## 4) Run backend API

From the API project directory:

```bash
cd CampAPI/CampAPI
dotnet restore
dotnet run
```

> By default, the frontend service currently points to `https://localhost:44314/api`.

If your API runs on a different URL/port, update:
- `CampUI/src/app/services/camps.service.ts`

## 5) Run frontend

In a separate terminal:

```bash
cd CampUI
npm install
ng serve -o
```

Open: `http://localhost:4200/`

## API Endpoints

Base URL: `https://localhost:44314/api`

### Camp APIs
- `GET /camp` — get all camps
- `POST /camp` — add a camp
- `GET /camp/{id}` — get camp by ID
- `PUT /camp/{id}` — update camp
- `DELETE /camp/{id}` — delete camp
- `GET /camp/search/{checkIn}/{checkOut}/{capacity}` — search available camps
- `GET /camp/filter` — filter camps

### Booking APIs
- `GET /booking` — get all bookings
- `POST /booking` — create booking
- `GET /booking/{brn}` — get booking by BRN
- `DELETE /booking/{brn}` — delete booking

## Common Development Notes

- The Angular app uses a hardcoded API base URL in `camps.service.ts`.
- Booking lookup and cancellation are BRN-based.
- Admin access and booking flows are available in the UI routes/modules.

## Troubleshooting

- **CORS / API connection issues:** verify backend is running and URL in frontend service matches backend URL.
- **Database login/connection issues:** verify SQL Server instance name and credentials in `appsettings.json`.
- **Angular build issues:** clear and reinstall dependencies:
  ```bash
  rm -rf node_modules package-lock.json
  npm install
  ```

## Demo Screens

> Dashboard
<img width="960" alt="home" src="https://github.com/Rsr0/Camp-Booking/assets/51770809/b1aeeaec-7574-485a-bf62-752c7be60a8f">

> Booking page
<img width="960" alt="Booking" src="https://github.com/Rsr0/Camp-Booking/assets/51770809/9850759a-8a37-4501-9c8e-7eb75a71fea4">

> Confirmation page
<img width="960" alt="confirmation" src="https://github.com/Rsr0/Camp-Booking/assets/51770809/ee40fbcd-4306-4191-900a-670a6919907d">

> Manage Booking
<img width="960" alt="Manage" src="https://github.com/Rsr0/Camp-Booking/assets/51770809/4a9bac8c-46bf-47a8-b89c-c226cd692912">

> Admin Login
<img width="960" alt="AdminLogin" src="https://github.com/Rsr0/Camp-Booking/assets/51770809/f27cb8c8-730f-419f-a745-6b7c0dfdd359">

> Admin Dashboard
<img width="960" alt="AdminDashboard" src="https://github.com/Rsr0/Camp-Booking/assets/51770809/59e67244-e64b-41a9-b58a-2b0a248e0e53">

> Add Camp
<img width="960" alt="Add" src="https://github.com/Rsr0/Camp-Booking/assets/51770809/69ffa9d4-8831-470b-8f6e-e83e91bcd39f">
