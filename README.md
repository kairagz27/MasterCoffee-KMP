# Master Coffee

**Coffee ordering MVP: a Kotlin Multiplatform customer app, a browser dashboard for café staff and one Go API.** A customer chooses a café and a drink, reviews the server-calculated price and places an order. Staff find it by order number or QR, confirm payment at the counter and update the order through pickup. The customer sees the actual status and order history in the app.

Kotlin Multiplatform · Compose Multiplatform · Ktor · Go/chi · PostgreSQL · Docker Compose

[Watch the 1-minute pickup demo](docs/evidence/2026-10-25/hybrid-handoff.mp4) · [Staff dashboard screenshot](admin/evidence/2026-10-25/order-390x844.png) · [Architecture](#architecture) · [Run locally](#run-locally) · [Русский](README.ru.md)

<p>
  <img src="docs/evidence/2026-10-25/02-created-qr.png" width="205" alt="1. Customer order created, showing its pickup QR code">
  <img src="docs/evidence/2026-10-25/04-ready-paid.png" width="205" alt="2. Staff marked the paid order ready for pickup">
  <img src="docs/evidence/2026-10-25/05-completed-paid.png" width="205" alt="3. Handoff completed and the order appears in history">
</p>

Real Android captures from a local test on a Xiaomi 15, shown in Russian: **order created → ready for pickup → picked up**. The video shows the last transition; no money was charged.

## My contribution

I'm **[Agzam Kairbek](https://github.com/kairagz27)**. I integrated the existing Compose app and Go backend into one local product and worked across the mobile, API and staff flows. The [backend import history](docs/backend-origin.md) is preserved.

- **Mobile checkout and recovery.** Moved ordering to the API and kept the pending request on the device. If the server creates an order but the response never arrives, restarting the app and retrying with the same key retrieves that order instead of creating another. [Kotlin ViewModel](composeApp/src/commonMain/kotlin/kz/master_coffee/app/presentation/CoffeeViewModel.kt) · [Recovery test evidence](docs/evidence/2026-10-25/recovery-proof.json)
- **Server-side price and order rules.** The API verifies the selected café, items and price, keeps a snapshot of the confirmed order, and enforces who can mark it paid or ready. Only eligible paid orders that were handed over count toward loyalty, once. [Go service](backend/internal/service/service.go) · [Integration tests](backend/internal/handlers/integration_test.go)
- **Staff dashboard.** Added the order queue, lookup by number or QR, and status controls. Starting a new lookup clears the previous order's actions, so a delayed or failed search cannot leave the wrong order's payment button active. [Browser code](admin/app.mjs) · [Browser verification](admin/evidence/2026-10-25/browser-smoke.json)

## Architecture

```mermaid
flowchart LR
    subgraph mobile["Customer app — Kotlin Multiplatform"]
        UI["Compose UI"] --> VM["ViewModel + StateFlow"]
        VM --> Client["Repository + Ktor client"]
        VM --> Store["Local cart and pending order"]
    end
    Client -->|REST quote, order and status| API["Go + chi: handler → service → repository"]
    Staff["Staff dashboard: HTML, CSS, JavaScript"] --> Proxy["nginx"]
    Proxy -->|REST lookup, payment and status| API
    API --> DB[("PostgreSQL: orders, sessions, loyalty")]
```

**The Go API is the source of truth** for prices, order state, staff permissions and loyalty. The app keeps a local cart and pending request, but does not report a successful order while offline. The QR identifies an order for staff; it is **not** a payment QR.

[Full architecture and database diagram](docs/architecture.md) · [OpenAPI contract](docs/openapi.yaml) · [Engineering decisions](docs/decisions.md)

## Run locally

With Docker and Compose v2, copy the example settings to `.env` and start the stack. Use the seeded accounts only on this local demo, not on a public server.

```sh
cp .env.example .env              # PowerShell: Copy-Item .env.example .env
docker compose up -d --build --wait
```

1. Open the [staff dashboard](http://localhost:8081) and sign in as `staff@mastercoffee.local` using the local `DEMO_PASSWORD` from `.env`. The API runs on [port 8080](http://localhost:8080/readyz).
2. For the customer app, open the repo in Android Studio with JDK 21 and Android SDK 36. Run the debug build on an Android emulator; its API URL defaults to `http://10.0.2.2:8080/api/v1`. Sign in as `customer@mastercoffee.local` with the same local demo password.
3. Place an order on the emulator, find its number in the dashboard, confirm test payment at the counter and mark it ready for pickup. The app updates from the API.

[Detailed setup, physical-device instructions and test commands](README.ru.md) · [Mobile notes](docs/mobile.md)

## Verification and limits

The [test report](docs/verification.md) records a complete order on a physical Xiaomi 15, lost-response recovery without a duplicate order, and PostgreSQL integration and backup/restore checks. The documented [CI run](https://github.com/kairagz27/MasterCoffee-KMP/actions/runs/40171565550) passed all five jobs, including Android emulator UI tests. [Current GitHub Actions runs](https://github.com/kairagz27/MasterCoffee-KMP/actions/workflows/ci.yml?query=branch%3Amain)

This is a **local MVP**, not a hosted service. The iOS target is configured but was not verified on macOS or an iPhone. The physical QR camera flow was not verified; staff can look up the order by number. In-app payments and refunds are not implemented.
