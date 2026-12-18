# 🚢 ShipConnect — Logistics Marketplace API

ShipConnect connects **startups** that need to ship goods with **shipping companies** that compete to deliver them.
A startup posts a shipment → shipping companies send offers → the startup accepts one, pays, tracks the shipment and rates the company.

> ITI 9-Month Professional Program — graduation project (2025), built as a team.

---

## ✨ Features

- **Accounts & roles** — register as a *Startup* or a *Shipping Company*, admin approval for pending accounts, JWT login, role management
- **Password reset** — reset code sent by email (MailKit), verify code, set new password
- **Shipments** — create, edit, delete, update status, look up by tracking code, filter by status
- **Offers** — shipping companies create / update / delete offers; startups compare and accept one
- **Payments** — PayPal checkout (create order → capture) with payment summaries
- **Ratings** — rate a company after delivery, company average rating, latest reviews
- **Real-time** — SignalR notifications (e.g. new registrations, offer updates) and chat messages per shipment
- **Admin dashboard** — shipment status counts, shipping method / scope breakdowns, monthly delivery performance, payment totals, startup & company counts

## 🧱 Architecture

- **CQRS with MediatR** — every use case is one request + handler, grouped by feature:

```
ShipConnect/
├── Controllers/          # thin controllers → _mediator.Send(...)
├── CQRS/
│   ├── Shipments/  {Commands, Queries}
│   ├── Offers/     {Commands, Queries}
│   ├── Payments/   {Commands, Queries}
│   ├── Ratings/ · Notification/ · ChatCQRS/ · Register/ · Login/ ...
│   └── StartUps/Orchestrator/   # multi-step flows
├── Repository/ + UnitOfWorkContract/   # Repository + Unit of Work over EF Core
├── Hubs/                 # SignalR hubs
├── DTOs/ · Models/ · Helpers/
```

- **Repository + Unit of Work** over Entity Framework Core
- **AutoMapper** for DTO mapping

## 🛠 Tech Stack

`.NET 8` · `ASP.NET Core Web API` · `Entity Framework Core` · `SQL Server` · `ASP.NET Identity` · `JWT` · `MediatR` · `AutoMapper` · `SignalR` · `PayPal Checkout SDK` · `MailKit` · `Swagger`

## 🚀 Getting Started

```bash
git clone https://github.com/remondaraafat/ShipConnect.git
cd ShipConnect/ShipConnect
```

Secrets are **not** stored in `appsettings.json`. Set them with [user-secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets):

```bash
dotnet user-secrets set "ConnectionStrings:ShipConnect" "Server=.;Database=ShipConnect;Trusted_Connection=True;TrustServerCertificate=True"
dotnet user-secrets set "JWT:SecritKey" "<a-random-string-of-at-least-32-characters>"
dotnet user-secrets set "SmtpSettings:SenderEmail" "<your-email>"
dotnet user-secrets set "SmtpSettings:Username" "<your-email>"
dotnet user-secrets set "SmtpSettings:Password" "<your-smtp-app-password>"
dotnet user-secrets set "PayPal:ClientId" "<paypal-sandbox-client-id>"
dotnet user-secrets set "PayPal:Secret" "<paypal-sandbox-secret>"
```

Then:

```bash
dotnet ef database update
dotnet run
```

Open Swagger at `https://localhost:<port>/swagger`.

## 👥 Team

Built by an ITI Assiut team, mentored by Mohamed Ahmed Sayed.
