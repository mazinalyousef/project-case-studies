# Sports Prediction Hub

Full-stack sports prediction platform. Users browse upcoming and live football matches, submit score predictions, vote for Player of the Match, track points and leaderboards, and manage league/team data. Built with an ASP.NET Core Web API backend and a Next.js (App Router) frontend.

## Tech Stack

### Backend (`Backend/`)
| Layer | Projects |
|-------|----------|
| API | `Backend/API` — ASP.NET Core Web API, controllers, Swagger |
| Application | `Backend/Application` — services, DTOs, interfaces, AutoMapper profiles |
| Infrastructure | `Backend/Infrastructure` — EF Core DbContext, Identity, repositories, external clients (api-football, Brevo email) |
| Domain | `Backend/Domain` — entities (User, match, prediction, vote, etc.) |

Key packages (`Backend/API/API.csproj`, `Backend/Infrastructure/Infrastructure.csproj`):
- .NET 8 (`net8.0`)
- Microsoft.EntityFrameworkCore 8.0.15
- Npgsql.EntityFrameworkCore.PostgreSQL 8.0.0 (PostgreSQL provider)
- Microsoft.AspNetCore.Identity.EntityFrameworkCore 8.0.15
- Microsoft.AspNetCore.Authentication.JwtBearer 8.0.15
- System.IdentityModel.Tokens.Jwt 8.0.15
- Swashbuckle.AspNetCore 6.6.2 (Swagger/OpenAPI)
- Microsoft.AspNetCore.OpenApi 8.0.15
- Magic.AutoMapper.Extensions.Microsoft.DependencyInjection 2.0.0

### Frontend (`my-app/`)
Next.js 16.1.6 (App Router), React 19.2.3, TypeScript 5, Tailwind CSS 4, PostCSS 4. UI/libs: `lucide-react` 1.16.0, `framer-motion` 12.38.0, `axios` 1.16.1, `js-cookie` 3.0.5, `jwt-decode` 4.0.0. ESLint 9 with `eslint-config-next`. Internationalization (en / ar).

## Key Features

**Authentication & accounts**
- Register, login, refresh-token rotation via HttpOnly cookie, logout
- Email confirmation flow (verify-email, resend verification) via Brevo
- JWT bearer authentication with role-based authorization (Admin)

**Matches**
- Browse matches by date, grouped by league
- Match detail pages: summary, lineups, statistics, team full profile
- League matches by slug and season (with World Cup year validation)

**Predictions**
- Submit score predictions for upcoming matches
- View "My Predictions" history (paginated) and total points
- Leaderboard of top predictors

**Voting**
- Match Player of the Match voting (within voting window)
- Monthly Player of the Month nominations and votes, with voting-window status

**Admin**
- Sync league matches, populate leagues/teams, trigger points calculation (Admin role)

**Other**
- Global statistics summary, league standings, top teams/players
- Protected admin routes, unauthorized page, i18n (English/Arabic)

## Project Structure

```
sports-prediction-hub/
├── README.md
├── Backend/
│   ├── SportsApp.sln
│   ├── API/                 # Controllers, Program.cs, appsettings, launchSettings, Swagger
│   │   └── Controllers/     # Auth, Matches, Leagues, Players, Prediction, MatchVote, Admin, Statistics
│   ├── Application/         # Services, interfaces, DTOs, mappings, helpers
│   ├── Infrastructure/      # DataContext, Identity, repositories, external clients
│   └── Domain/              # Entities
└── my-app/                  # Next.js frontend
    ├── app/                 # App Router pages (matches, predictions, leagues, login, admin, etc.)
    ├── components/          # UI components (MatchVotePortal, PredictionList, Leaderboard, ...)
    ├── context/             # Auth context
    ├── hooks/, lib/, types/, public/
    └── package.json
```

## Running Locally

### Backend (ASP.NET Core API)

Requirements: [.NET 8 SDK](https://dotnet.microsoft.com/download) and a PostgreSQL database.

1. Configure the connection string:
   - Copy `Backend/API/appsettings.Example.json` to `Backend/API/appsettings.json` (create it if no example exists).
   - Set `ConnectionStrings:DefaultConnection` to your PostgreSQL instance.
   - Configure `JWT:Secret`, `JWT:ValidIssuer`, `JWT:ValidAudience`, and `FrontendSettings:BaseUrl` (never commit real secrets).

2. Restore and run:

```bash
cd Backend/API
dotnet restore
dotnet run
```

The API listens on `http://localhost:5188` (HTTP) / `https://localhost:7128` (HTTPS) by default. Swagger is available at `/swagger` in Development.

### Frontend (Next.js)

Requirements: [Node.js](https://nodejs.org/) (v20+) and npm.

1. Install dependencies:

```bash
cd my-app
npm install
```

2. Configure environment variables:
   - Copy `.env.example` to `.env.local`.
   - Set `NEXT_PUBLIC_API_URL` to your running backend (e.g. `http://localhost:5188`).
   - Never commit real values to `.env.local`.

3. Run the dev server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Notes
- The backend CORS policy allows `http://localhost:3000` for local development.
- `appsettings.json`, `.env`, and `.env.local` are gitignored and must not contain committed secrets.
