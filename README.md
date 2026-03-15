# ≋ Sangomar

> **Bougeons ensemble** — West Africa's first home-grown mobility super-app.

[![Organization](https://img.shields.io/badge/org-Sangomar--Factory-E8651A)](https://github.com/Sangomar-Factory)
[![Status](https://img.shields.io/badge/status-In%20Development-1A4E8A)]()
[![Phase](https://img.shields.io/badge/phase-1%20Carpooling-F0B429)]()
[![Markets](https://img.shields.io/badge/markets-🇸🇳%20🇳🇬%20🇨🇮-green)]()

---

## 🌊 What is Sangomar?

Sangomar is a West African mobility super-app launching simultaneously in **Senegal, Nigeria and Ivory Coast**. Named after the mythical Île de Sangomar — a place of passage and connection — the app bridges the gap between how West Africans already move and the technology that can make it better.

### Three Verticals

| Vertical | Description | Launch |
|---|---|---|
| 🚗 **Carpooling** | Journey mode + daily commute subscriptions | Phase 1 — Month 1 |
| 🚖 **Taxi** | On-demand private rides, lowest fees in market | Phase 2 — Month 7 |
| 🛵 **Delivery** | Parcels & food by bike/moto | Phase 3 — Month 13 |

---

## 🏗️ Repository Structure

```
sangomar/
├── docs/                          # Product & business documentation
│   ├── product/                   # Feature specs, user flows, wireframes
│   ├── business/                  # Business model, GTM, financial model
│   └── backlog/                   # Sprint plans and dev backlog
├── apps/
│   ├── passenger/                 # Passenger mobile app (React Native)
│   ├── driver/                    # Driver mobile app (React Native)
│   └── admin/                     # Admin web dashboard
├── backend/
│   ├── auth-service/              # Authentication & user management
│   ├── trip-service/              # Trip lifecycle management
│   ├── matching-engine/           # Driver-passenger matching
│   ├── pricing-engine/            # Fare calculation
│   ├── payment-service/           # Payments & payouts
│   ├── notification-service/      # Push, SMS, WhatsApp
│   └── api-gateway/               # Entry point, routing, rate limiting
├── infra/
│   ├── terraform/                 # AWS infrastructure as code
│   ├── docker/                    # Docker configs
│   └── ci-cd/                     # GitHub Actions workflows
└── shared/
    ├── types/                     # Shared TypeScript types
    └── utils/                     # Shared utilities
```

---

## 🚀 Tech Stack

| Layer | Technology |
|---|---|
| **Mobile** | React Native + TypeScript |
| **Backend** | Node.js + TypeScript |
| **Database** | PostgreSQL + PostGIS |
| **Cache** | Redis |
| **Maps** | Mapbox + OSRM |
| **Payments** | Flutterwave + Wave API |
| **Notifications** | Firebase FCM + Twilio + WhatsApp Business API |
| **KYC** | Smile Identity |
| **Infrastructure** | AWS (Cape Town region) |
| **CI/CD** | GitHub Actions + Docker |

---

## 🗓️ Development Timeline

```
Months -6 to  0  │ 🏗️  Foundation & Core Build
Months  1 to  6  │ 🚗  Phase 1: Carpooling MVP Launch
Months  7 to 12  │ 🚖  Phase 2: Taxi Launch
Months 13 to 18  │ 🛵  Phase 3: Delivery Launch
```

---

## 📋 MVP Backlog

The full product backlog is available in the `docs/backlog/` folder:

- **`Sangomar_MVP_DevPlan_Backlog.xlsx`** — Complete 98-story backlog, 24-sprint plan, tech tasks, and progress tracker

**Backlog stats:**
- 📦 12 Epics
- 📌 98 User Stories
- 🏗️ 30 Tech Tasks
- 🔁 24 Weekly Sprints
- 👥 8-person team
- ⏱️ 6-month build

---

## 🌍 Target Markets

| Country | Primary City | Key Corridors |
|---|---|---|
| 🇸🇳 Senegal | Dakar | Parcelles → Plateau, Guédiawaye → Centre-ville |
| 🇳🇬 Nigeria | Lagos, Abuja | Lekki → Victoria Island, Ikeja → VI |
| 🇨🇮 Ivory Coast | Abidjan | Cocody → Plateau, Yopougon → Zone 4 |

---

## 💰 Business Model

| Vertical | Driver Keeps | Platform |
|---|---|---|
| 🚗 Carpooling | **95%** | 5% booking fee |
| 🚖 Taxi | **90%** | 10% commission |
| 🛵 Delivery | **88%** | 12% commission |

**Lowest driver fees in West Africa.** That's our acquisition weapon.

---

## 🤝 Contributing

This repository is private during the development phase.
Team members should read [CONTRIBUTING.md](./CONTRIBUTING.md) before submitting PRs.

---

## 📄 License

Proprietary — © 2025 Sangomar / Sangomar-Factory. All rights reserved.

---

*≋ Sangomar — Bougeons ensemble*
