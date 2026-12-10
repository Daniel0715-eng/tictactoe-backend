# Tic Tac Toe backend

Two Spring Boot 3.5 / Java 25 services back the game:

- **auth-service** (`localhost:8081`): sign up and sign in, BCrypt password hashes, and 24-hour JWTs.
- **game-service** (`localhost:8082`): authenticated games against a simple computer opponent; game state and player profiles are stored in MySQL.
- **Kafka**: auth publishes `users.registered`; game consumes it to create player profiles.

## Run the stack

Install Docker Desktop, then from this directory run:

```powershell
$env:ENTRA_TENANT_ID = "<your Entra tenant ID>"
$env:ENTRA_CLIENT_ID = "<your app registration client ID>"
docker compose up --build
```

MySQL stores auth and game data in separate databases on the same instance. Kafka, MySQL, and both services start together. For local development without Docker, run `mvn spring-boot:run` from each service folder after starting MySQL and Kafka; the default local database credentials are `root` / `root`.

To enable Microsoft sign-in, register a single-page application in Microsoft Entra ID with `http://localhost:5173` as a redirect URI. Set `ENTRA_TENANT_ID` and `ENTRA_CLIENT_ID` in the backend environment, and set matching `VITE_ENTRA_TENANT_ID` and `VITE_ENTRA_CLIENT_ID` values in `tictactoe-frontend/.env.local` when using Vite locally. The frontend shows the Microsoft sign-in button only when both IDs are configured. No client secret is used by this SPA flow.

Email/password signup and signin require the backend stack to be running. When starting only the Vite frontend, it proxies `/api/auth` and `/api/games` to the backend services on ports 8081 and 8082.

The default JWT key and database credentials are for local development only. Set a private `JWT_SECRET` (Base64-encoded, at least 256 bits) and change database credentials before deploying.

## API

All request and response bodies use JSON.

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/auth/signup` | Create an account (`email`, `displayName`, `password`) |
| POST | `/api/auth/signin` | Sign in (`email`, `password`) |
| POST | `/api/auth/sso` | Verify a Microsoft Entra ID token (`idToken`) and issue a game JWT |
| POST | `/api/games` | Start a game (Bearer JWT required) |
| GET | `/api/games` | List your recent games (Bearer JWT required) |
| POST | `/api/games/{gameId}/moves` | Play a square (`cell`: 0-8, row-major; Bearer JWT required) |

Auth responses include a `token` and basic `user` profile. Send the token as `Authorization: Bearer <token>` to the game service. The `board` response is a 9-character string: `.` is empty, `X` is you, and `O` is the computer. Game statuses are `ACTIVE`, `X_WON`, `O_WON`, and `DRAW`.

SSO-created users are matched by the Entra tenant and object IDs in their verified token. Existing password accounts are not automatically linked by email; users with an existing account should continue using email/password.
