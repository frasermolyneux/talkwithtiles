# Talk With Tiles agent brief

Talk With Tiles is an ASP.NET Core MVC application with PostgreSQL,
certificate-backed Microsoft/Entra authentication and constrained container
packaging. See `docs/container-runtime.md` before runtime changes.

Follow the shared [delivery workflow](https://github.com/frasermolyneux/.github/blob/main/docs/delivery-workflow.md). Repository-specific exceptions are listed below.

## Repository layout

- `src/MX.TalkWithTiles.slnx` - application and unit-test projects
- `src/MX.TalkWithTiles.Web` - MVC application
- `src/*.Tests` - xUnit test projects
- `e2e`, `fixtures`, `helpers`, `pages` - Playwright tests and support code
- `specs` - Playwright test plans
- `terraform` - Azure identity and runtime infrastructure
- `.github/workflows` - CI and deployment workflows

## Common commands

```pwsh
dotnet build src\MX.TalkWithTiles.slnx
dotnet test src\MX.TalkWithTiles.slnx
dotnet format src\MX.TalkWithTiles.slnx --verify-no-changes

npm ci
npx playwright test --project=chromium

terraform -chdir=terraform fmt -check -recursive
terraform -chdir=terraform init -lockfile=readonly -backend-config=backends/dev.backend.hcl
terraform -chdir=terraform validate
```

Use the narrowest relevant build, test, or format command while iterating. The
Playwright configuration starts the app against a disposable PostgreSQL
database. Set `TEST_POSTGRES_PASSWORD` and `TEST_POSTGRES_PASSWORD_FILE`; retain
one worker. Runtime Quality provides real PostgreSQL and constrained image tests.

## Repository constraints

- Use the SDK selected by `global.json`.
- Preserve the `GameEngine` and manager-factory architecture described in the
  repository Copilot instructions.
- Authentication uses Microsoft.Identity.Web, tenant common and the existing
  organisational/personal Microsoft registration, with an ephemeral private PFX
  loaded from a base64 text secret. Do not introduce client secrets.
- Playwright tests share PostgreSQL state and must remain single-worker.
- Never trust arbitrary forwarded headers; Production requires explicit Caddy IPs.
- Keep Azure deploy workflows blocked; do not change infrastructure, identity
  ownership or destroy workflows without separate authorization.
- Keep infrastructure changes within the existing Terraform environment,
  naming, backend, and variable layout.

## Authoritative guidance

- [Repository Copilot instructions](.github/copilot-instructions.md)
- [Architecture overview](docs/architecture-overview.md)
- [Development workflows](docs/development-workflows.md)
- [Playwright configuration](playwright.config.ts)
