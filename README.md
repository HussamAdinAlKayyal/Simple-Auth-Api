# Simple-Auth-Api

An ASP.NET Core 8 Web API for user authentication and per-user todo management. It uses ASP.NET Core Identity, JWT access tokens, SQL Server, and Entity Framework Core migrations.

## Features

- Register and sign in with an email address or username.
- JWT access tokens and refresh tokens. Refresh tokens are stored in the database and returned to clients in an HTTP-only cookie.
- Optional authenticator-app two-factor authentication.
- Role-protected user administration endpoints.
- Create, read, update, and delete todos; regular users can only access their own todos.
- Swagger UI in the Development environment.

## Requirements

- .NET 8 SDK
- SQL Server, with a database connection string accessible to the application

## Run locally

1. Configure `ConnectionStrings:Default` in `appsettings.json`, user secrets, or environment variables for your SQL Server instance. The checked-in value uses SQL Server integrated security and a local `AuthDb` database.
2. Configure the JWT settings as described below before using authenticated endpoints.
3. From the project directory, run:

   ```sh
   dotnet restore
   dotnet run
   ```

   On startup the application applies pending EF Core migrations and seeds its initial roles and administrator. In Development, open the Swagger URL printed by `dotnet run` (typically `/swagger`).

### Configuration note

JWT configuration currently needs to be aligned before authentication can work reliably. `JwtService` uses `Jwt:AuthIssuer` and `Jwt:AuthKey`, while bearer-token validation in `WebApplicationBuilderExtensions` reads `Jwt:Issuer` and `Jwt:Key`. The checked-in `appsettings.json` defines the former names, not the latter. Also ensure the `JwtOptions` values are bindable by configuration. Use long, unique signing keys and keep production secrets out of source control.

The checked-in settings are development defaults, not production credentials. The administrator seed is currently hard-coded in `WebApplicationExtensions.SeedDbAsync` as username `Admin` and password `Admin-123`; replace this behavior and credential before deployment.

## Authentication API

All routes are under `/api/auth`. Request bodies use JSON.

| Method | Route | Description |
| --- | --- | --- |
| `POST` | `/register` | Register a user. Accepts `username`, `firstName`, `lastName`, `email`, `password`, `confirmPassword`, and optional `twoFactorEnabled`. |
| `POST` | `/login-using-email` | Sign in with `email` and `password`. |
| `POST` | `/login-using-username` | Sign in with `username` and `password`. |
| `POST` | `/2fa/verify` | Verify a two-factor code using `code` and `challengeToken`. |
| `GET` | `/refresh` | Exchange the refresh-token cookie for a new access token. |
| `POST` | `/logout` | Log out and clear the refresh-token cookie. |
| `GET` | `/me` | Get the signed-in user's details. Requires the `User` role. |
| `GET` | `/all` | List users. Requires the `Admin` role. |
| `POST` | `/add-role/{id}` | Add the supplied `role` query parameter to a user. Requires the `Admin` role. |
| `POST` | `/admin/revoke-all` | Revoke all refresh tokens. Requires the `Admin` role. |

Successful register/login responses include a `token` (the access token); the refresh token is set as an HTTP-only cookie. Send the access token on protected requests as `Authorization: Bearer <token>`. Two-factor-enabled sign-ins require the challenge token and authenticator code at `/2fa/verify`.

## Todo API

Routes are under `/api/todos`. Todo creation accepts a `title` and optional `description`; updates accept optional `title`, `description`, and `isCompleted` fields. IDs are integers.

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/` | List todos associated with the signed-in administrator. Requires the `Admin` role. |
| `GET` | `/{id}` | Get one of the signed-in user's todos. Requires the `User` role. |
| `POST` | `/` | Create a todo for the signed-in user. Requires the `User` role. |
| `POST` | `/list` | Create multiple todos for the signed-in user. Requires the `User` role. |
| `PUT` | `/{id}` | Update one of the signed-in user's todos. Requires the `User` role. |
| `DELETE` | `/{id}` | Delete one of the signed-in user's todos. Requires the `User` role. |
| `GET` | `/admin/all` | List all todos. Requires the `Admin` role. |
| `DELETE` | `/admin/{id}` | Delete any todo. Requires the `Admin` role. |

For example, create a todo with `POST /api/todos`:

```json
{
  "title": "Read the project README",
  "description": "Review the API and setup instructions"
}
```

## Data and error handling

The API uses SQL Server via Entity Framework Core. Database migrations are applied automatically at startup. Unhandled application exceptions are returned as Problem Details responses; validation errors are handled by ASP.NET Core's `[ApiController]` behavior.
