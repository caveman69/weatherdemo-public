# WeatherDemo

Real-time, multi-tenant weather-monitoring demo — live at **[weatherdemo.com](https://weatherdemo.com)**.

A **Simulator** pulls live observations from the US National Weather Service and publishes them over
**MQTT**. An **Ingestor** validates and stores each reading and forwards it onto a broadcast queue. A
**.NET 10 Azure Functions** app serves the API and bridges MQTT → **SignalR** for real-time push. A
**Vue 3 SPA** renders it all on an interactive Leaflet map with a live table, KPIs, and a wind rose.

It runs across three tenants in deliberately different industries — **energy/utilities** (American
Electric Power), **oil & gas** (ConocoPhillips), and **wildland fire** (Colorado Division of Fire
Prevention & Control) — with **150 simulated stations** reporting continuously.

## Why it exists

It's a portfolio project built to show senior full-stack + cloud engineering end-to-end: a genuine IoT
ingestion pipeline (real MQTT broker, live upstream data, at-least-once processing), real-time push at
scale, multi-tenant auth and data isolation, and a **sleep-first serverless architecture engineered to
run the whole public site for under $5/month** — with automated budget guardrails so it can never
surprise-bill.

The engineering story is written up in four overview docs, published on the live site:

- **[Architecture](https://weatherdemo.com/architecture)** — the serverless topology and how a reading travels end-to-end
- **[Design](https://weatherdemo.com/design)** — codebase conventions, the front-end architecture, and the testing strategy
- **[Cost](https://weatherdemo.com/cost)** — the free-tier posture, per-service breakdown, and budget/kill-switch guardrails
- **[Delivery](https://weatherdemo.com/delivery)** — the four-tier CI/CD pipeline, standards enforcement, and review philosophy

## Tech stack

| Layer | Technology |
|---|---|
| Backend | .NET 10, C# 14, Azure Functions (isolated worker), Minimal API conventions |
| Real-time | Azure SignalR Service (`Microsoft.Azure.SignalR.Management`) |
| Messaging | MQTT — Eclipse Mosquitto 2, MQTTnet 4 (over WebSocket in the cloud) |
| Data | Dapper + SQLite / SQL Server · Azure Table Storage · EF Core 10 (ASP.NET Identity) |
| Auth | ASP.NET Core Identity + cookie auth, multi-tenant `TenantId` claim |
| Frontend | Vue 3 + Vite + TypeScript (strict), Pinia, Vue Router 4, Leaflet, Chart.js — custom CSS design tokens (light/dark) |
| Cloud | Cloudflare · Azure Static Web Apps · Azure Functions (Consumption) · Azure Container Apps · Table Storage · Azure SQL Free |
| Testing | xUnit · Vitest · Playwright (Chromium + Firefox) |
| Local dev | Docker Compose (nginx, Mosquitto, Azurite, SignalR emulator) |

## Solution structure

The .NET solution lives under `app/` (`app/WeatherDemo.sln`):

| Project | Purpose |
|---|---|
| `WeatherDemo.Simulator` | Publishes NWS-backed telemetry over MQTT (QoS 1, retained, Last-Will) |
| `WeatherDemo.Ingestor` | Subscribes, validates (Good/Suspect/Missing), persists, and enqueues for broadcast |
| `WeatherDemo.Functions` | .NET 10 isolated Functions worker — `/api/*`, SignalR negotiate + lifecycle, the queue-drain broadcaster |
| `WeatherDemo.Dashboard` | Hosts the compiled Vue 3 SPA (`client/`) |
| `WeatherDemo.Data` | Dapper + Table Storage repositories behind `IReadingsRepository` / `IStationsRepository` |
| `WeatherDemo.Auth` | ASP.NET Identity, cookie auth, tenant claim, Data Protection key storage |
| `WeatherDemo.Nws` | Resilient NWS HTTP client — rate limiting, caching, circuit breaker |
| `WeatherDemo.Shared` | Domain models, MQTT topic constants, validation core, broadcast-queue contracts |
| `WeatherDemo.Tests` | xUnit unit + integration tests (in-memory SQLite) |

## Getting started (local)

> **Reading this in the public showcase repo?** `weatherdemo-public` presents the architecture, selected
> source, and documentation, but intentionally does **not** include the full application source — so the
> quickstart below can't be run from it. It runs only from the complete repository, access to which is
> available on request.

Given the full source, the whole stack runs locally in Docker with no Azure resources or credentials —
the SPA, API, MQTT broker, storage emulator, and a SignalR emulator all come up together behind an nginx
entry point:

```bash
# from the repo's app/ folder
docker compose up -d --build
# open http://localhost:8080  →  log in with a seeded local demo account
docker compose down -v            # tear down (removes local volumes)
```

## Build, test, and the local gate

```bash
dotnet build app/WeatherDemo.sln                              # 0 warnings (warnings-as-errors)
dotnet test  app/WeatherDemo.Tests/WeatherDemo.Tests.csproj   # backend unit + integration
( cd app/WeatherDemo.Dashboard/client && npm ci && npm test ) # front-end (Vitest)
```

A single script runs the full pre-merge gate — the same steps CI runs (build, format, tests,
type-check, a Docker smoke, and Playwright):

```bash
./scripts/check.ps1     # Windows
./scripts/check.sh      # Linux / CI parity   (--list-steps, --step <name>)
```

## MQTT topic schema

```
stations/{region}/{stationId}/telemetry   ← composite weather payload (JSON)
stations/{region}/{stationId}/status      ← online/offline heartbeat (JSON)

Wildcard subscription: stations/#
```

## License

Portfolio / demonstration project. © 2026 Brice Cave. Not licensed for reuse — please reach out before
reusing any part.
