# API Deployment

## Where it runs

Live at `https://company-verification.onrender.com`. Hosted on Render as a web service (free tier). The free tier spins down after 15 minutes of inactivity; the first request after sleep takes 30–60 seconds.

## How deploys work

Push to `main` → GitHub Actions runs `dotnet test` → Render watches for that check to pass → Render builds and deploys from the `Dockerfile`.

No manual step. If tests fail, Render does not deploy.

## Render setup

The `Dockerfile` sets `ASPNETCORE_HTTP_PORTS=10000` (Render's default port). No port config needed in Render.

Two env vars must be set in the Render dashboard under Environment:

| Variable | What it is |
|---|---|
| `ABR__Guid` | GUID from abr.business.gov.au (AU adapter) |
| `Nzbn__SubscriptionKey` | Subscription key from portal.api.business.govt.nz (NZ adapter) |

`__` is the .NET env var separator for nested config (maps to `ABR:Guid` and `Nzbn:SubscriptionKey` in `appsettings.json`).

If a key is missing, the service starts and logs a startup warning; that country returns unsupported at runtime.

## Testing

**Live endpoint:**

```
GET https://company-verification.onrender.com/verify?name=spark&country=NZ
GET https://company-verification.onrender.com/verify?name=telstra&country=AU
```

**Local:** use `CompanyVerification.Api/CompanyVerification.Api.http` (pre-wired to `http://localhost:5212`).
