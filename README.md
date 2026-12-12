<div align="center">

# 🚨 Incident Alert

![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-14-239120?logo=csharp&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-MassTransit-FF6600?logo=rabbitmq&logoColor=white)
![ML.NET](https://img.shields.io/badge/ML.NET-4-512BD4?logo=dotnet&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Tests](https://img.shields.io/badge/tests-494_passing-2EA44F)

**Citizens report incidents on a map; moderators approve them before anyone sees them.**
**Four ASP.NET Core microservices over RabbitMQ, with two React apps in front.**

<img src="images/demo.gif" alt="Incident Alert demo: a citizen reports a fallen tree on the public map, a moderator opens it in the moderation queue and approves it, and the report appears on the public map" width="880">

</div>

---

## 🌐 Live demo

| App | Link |
| --- | --- |
| 🌍 Public app: browse the map and report an incident, no sign-in | **[incident-alert-web.onrender.com](https://incident-alert-web.onrender.com)** |
| 🛡️ Moderation app: review, approve, statistics, ML groups | **[incident-alert-admin.onrender.com](https://incident-alert-admin.onrender.com)** |

- **The first load can take up to a minute.** The services run on free hosting and sleep when nobody uses them; the apps open at
  once and show a wake-up screen until the services answer.
- **Sign in to the moderation app with one click**, as the demo moderator or the demo administrator.
- **The data resets every few hours.** Demo accounts can moderate but not manage accounts, and uploads are replaced by preset photos.

---

## 🔒 Code on request

The source code is private; I'm happy to walk you through the code and the architecture on request: [get in touch](https://pero-grubac.github.io/#contact).

The full case study, with the design decisions: [pero-grubac.github.io/projects/incident-alert](https://pero-grubac.github.io/projects/incident-alert/)

---

## 📌 What it does

**Incident Alert** lets citizens report what is happening around them (a fire, a flood, a traffic problem, a crime) at a place on
the map, with photos. Nothing they send goes public straight away: every report waits in a moderation queue, and only when a
moderator approves it does it appear on the public map, count in the statistics and get grouped with similar reports by an ML model.

Each audience has its own app. Citizens use the public app without an account; moderators and administrators sign in to the
moderation app. Both apps are in Serbian and English, with a light and a dark theme, and work on a phone.

---

## 🏗️ Architecture

Four ASP.NET Core services. The two that keep data each own their database and never share tables: everything that crosses a
service boundary is a message or an HTTP call.

```mermaid
flowchart LR
    subgraph Apps["React apps"]
        CIT["🌍 Public app"]
        MOD["🛡️ Moderation app"]
    end

    subgraph Services["ASP.NET Core services"]
        API["Public API<br/>approved incidents, new reports, photos"]
        MGMT["Management<br/>queue, decisions, categories, accounts, sign-in"]
        ML["ML<br/>groups similar reports"]
        STATS["Statistics<br/>hot spots and trends"]
    end

    DB1[("PostgreSQL<br/>published incidents")]
    DB2[("PostgreSQL<br/>moderation queue, accounts")]
    MQ{{"RabbitMQ"}}

    CIT -- "read, report" --> API
    MOD -- "JWT" --> MGMT
    MOD -- "JWT" --> ML
    MOD -- "JWT" --> STATS
    API --> DB1
    MGMT --> DB2
    API -- "new report, photos included" --> MQ
    MQ --> MGMT
    MGMT -- "approved report, category changes" --> MQ
    MQ --> API
    ML -- "published incidents" --> API
    STATS -- "published incidents" --> API
```

### Life of a report

```mermaid
sequenceDiagram
    autonumber
    actor C as Citizen
    participant API as Public API
    participant MQ as RabbitMQ
    participant M as Management
    actor Mod as Moderator

    C->>API: report with photos
    API->>MQ: report created (photos as bytes)
    MQ->>M: consume
    M->>M: store it as pending
    Mod->>M: review the queue (JWT)
    Mod->>M: approve
    M->>MQ: report approved
    MQ->>API: consume
    API->>API: create the place if new, link categories, save photos
    C->>API: the incident is on the public map
```

- **Moderation is a separate service with its own database.** Nothing a citizen sends reaches the public data until a moderator
  approves it, so the public side never has to filter out unreviewed reports.
- **Messages carry the whole report, photos included.** The services stay independent, and an approval is applied even if the
  public service restarts in between: RabbitMQ keeps the message.
- **Categories are owned by Management** and pushed to the public service as events, so both sides check reports against the same list.
- **Statistics and ML are stateless.** They read published incidents and compute on request; there is no third copy of the data.
- **One signing key, four services.** Management signs the JWT; every other service validates it, so the analysis and the public
  API's staff-only writes are not open to everyone.

---

## ✨ Features by role

### 🌍 Citizens (public app, no sign-in)

<img src="images/public-app.gif" alt="Incident Alert public app: opening an incident from the list, reporting a road closure by clicking the map, then switching to the dark theme and Serbian" width="880">

- 🗺️ **Live map** of approved incidents, one pin per place in its category's color; nearby places cluster when zoomed out
- 📅 **Filters** by period (today, 7 days, 30 days, a year, a custom range) and by category, for the map and the list together
- 🔍 **Address search** with suggestions from OpenStreetMap
- 📍 **Report anywhere**: click the map or pick a search result, fill in a short form, add up to five photos
- 🏠 **Place page**: every report for one place, with counts per category and a photo gallery

### 🛡️ Moderators (moderation app)

<img src="images/moderation-app.gif" alt="Incident Alert moderation app: the hot spots overlay, approving one report and rejecting another, the statistics with the daily trend and hot-spot map, the ML groups of similar reports and adding a category" width="880">

- 🗺️ **The queue on a map**: pending reports pinned where they happened, with a list beside them and filters by period and status
- ⚖️ **One-click decisions**: approve and publish, reject (and back to pending), or delete, with the photos and a mini map
- 🔥 **Hot spots**: a heat-map layer of published incidents
- 📊 **Statistics**: busiest places, most reported categories, hot spots per category, reports per day and a hot-spot map
- 🤖 **Similar reports**: ML.NET k-means clusters of published incidents, with the words they share
- 🏷️ **Categories**: add, rename and delete; the public app follows through the message bus

### 🧑‍💼 Administrators

- ✅ **Accounts need approval**: a registration or a first Google sign-in only creates an account; an administrator approves,
  revokes or deletes it
- 🔑 **Google sign-in verified on the server**: the API checks Google's ID token itself (signature, audience, expiry) and accepts
  only verified addresses of the allowed domain

### 🎭 The public demo

- **Demo mode** turns a deployment into a safe public demo: preset photos instead of uploads, text and place rules, report caps,
  rate limits, and demo accounts that can moderate but not administer, all enforced by the services themselves
- **A scheduled reset** brings both databases back to the demo data every six hours

---

## 🛠️ Tech stack

| Technology | Usage |
|------------|-------|
| ASP.NET Core 10, C# 14 | Four REST APIs |
| Entity Framework Core 10 + Npgsql | Data access and migrations; each stateful service has its own PostgreSQL schema |
| MassTransit 8 + RabbitMQ | Events between the services, with retries and error queues |
| ASP.NET Identity + JWT Bearer | Accounts, roles and authorization across all four services |
| Google.Apis.Auth | Verifying Google ID tokens on the server |
| ML.NET 4 | Text featurization and k-means clustering |
| React 18, Vite 6, MUI 6 | The public and the moderation app |
| Leaflet + OpenStreetMap | Maps, clustering, the heat-map layer and address search |
| MUI X Charts | Statistics charts |
| xUnit, NSubstitute, MassTransit test harness, Vitest, Testing Library | 345 backend and 149 frontend tests |
| Docker + Docker Compose | The whole stack in one command |
| GitHub Actions | Build, test, database and end-to-end smoke tests, deploys |
| Render, managed PostgreSQL, managed RabbitMQ | The live demo, on free tiers |

---

<div align="center">

[Live demo](https://incident-alert-web.onrender.com) · [Case study](https://pero-grubac.github.io/projects/incident-alert/) · [Contact](https://pero-grubac.github.io/#contact)

</div>
