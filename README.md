<div align="center">

# Teyvat Codes

**Automated Genshin Impact Redeem-Code Monitoring Platform**

[![React](https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-61DAFB?style=flat-square&logo=react&logoColor=black)](#tech-stack)
[![Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind%20CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](#tech-stack)
[![Spring Boot](https://img.shields.io/badge/Backend-Java%20%2F%20Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)](#tech-stack)
[![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)](#tech-stack)
[![License: MIT](https://img.shields.io/badge/License-MIT-D4AF37?style=flat-square)](#license)

*Zero manual code entry. Automatic official-source monitoring, extraction, validation, and real-time player updates.*

</div>

---

## Table of Contents

- [Overview](#overview)
- [Core Principles](#core-principles)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Database Schema](#database-schema)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [Development Roadmap](#development-roadmap)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## Overview

**Teyvat Codes** is a full-stack web application built for Genshin Impact players who want newly released redeem codes, reward breakdowns, and direct redemption access without relying on manual curation.

A scheduled **Spring Boot** monitoring engine periodically inspects accessible official HoYoverse channels (announcements, news pages, Special Program updates, and official social feeds), extracts codes and reward details, prevents duplicates, stores verified records in **MySQL**, and serves them to a responsive **React + TypeScript** frontend.

---

## Core Principles

| Principle | Implementation |
| :--- | :--- |
| **Zero Manual Code Entry** | No manual admin panel or human code-entry form. All codes enter the database exclusively through automated source monitoring. |
| **Conservative Status Accuracy** | Codes are classified as `ACTIVE`, `EXPIRED`, or `UNVERIFIED`. Validity is never fabricated when expiry or live status cannot be confirmed. |
| **Official Redemption Flow** | The **Redeem** action redirects directly to [`https://genshin.hoyoverse.com/en/gift`](https://genshin.hoyoverse.com/en/gift). User credentials are never collected or stored. |
| **Strict Platform Compliance** | No reliance on nonexistent official APIs and no bypassing of authentication, CAPTCHAs, or access controls. |

---

## Key Features

### Automated Source Monitoring
- **Modular Monitors:** Pluggable `SourceMonitor` components for official HoYoverse news, announcements, Special Program notices, and accessible feeds.
- **Scheduled Execution & Retries:** Configurable polling intervals with retry handling and persistent `MonitoringLog` records for every check and failure.
- **Extraction & Validation:** Parses code strings, reward descriptions, known expiry timestamps, source URLs, and discovery timestamps—validating every payload and preventing duplicates before persistence.
- **Controlled AI Fallback:** Uses AI-assisted extraction only when unstructured text requires it, always gated by deterministic validation.
- **Automatic Expiry Tracking:** Marks codes as `EXPIRED` automatically once reliable expiration timestamps pass.

### Player Web Interface
- **Genshin-Inspired Aesthetic:** Minimal cream, white, and gold UI with subtle animations and mobile-first responsiveness.
- **Clean Code Cards:** Displays the code, rewards, status badge (`Active`, `Expired`, `Unverified`), discovery date, known expiry date, and clickable source link.
- **One-Click Actions:** Instant **Copy Code** button and direct **Redeem** redirect to HoYoverse's official gift page.
- **Search, Filter & Sort:** Filter by status, search by code or reward, and sort newest discoveries first with automatic background refresh.
- **Resilient UX States:** Dedicated loading, empty, and error states across Home, Redeem Codes, and Code/Source Detail views.

---

## System Architecture

```text
Official HoYoverse Sources
(Announcements • News • Special Programs • Accessible Channels)
        │
        ▼
┌──────────────────────────────────────────────────────────┐
│                   Spring Boot Backend                    │
│                                                          │
│  Scheduler ──▶ SourceMonitor ──▶ Parser ──▶ CodeExtractor│
│                     │                            │       │
│               MonitoringLog                  Validator   │
│                                                  │       │
│  REST Controllers ◀── Services ◀── Repositories ◀┘       │
└───────────────────────────┬──────────────────────────────┘
                            │
                            ▼
                      MySQL Database
        (redeem_code • code_source • monitoring_log)
                            ▲
                            │ REST API (JSON + Auto-Refresh)
┌───────────────────────────┴──────────────────────────────┐
│            React + TypeScript + Tailwind CSS             │
│     Home  •  Redeem Codes  •  Code & Source Details      │
└──────────────────────────────────────────────────────────┘
```

---

## Tech Stack

- **Frontend:** React, TypeScript, Tailwind CSS
- **Backend:** Java, Spring Boot, Spring Data JPA, Hibernate, REST APIs, Spring Scheduling
- **Database:** MySQL
- **Build & Tooling:** Maven, Git, GitHub
- **Deployment Target:** Vercel (Frontend), Render (Backend), Managed Cloud MySQL

---

## Database Schema

| Table | Purpose | Key Columns |
| :--- | :--- | :--- |
| **`redeem_code`** | Discovered redeem codes and metadata | `id`, `code` (unique), `reward_description`, `status`, `discovery_date`, `expiry_date`, `verification_status`, `source_url`, `created_at`, `updated_at` |
| **`code_source`** | Registered official sources | `id`, `source_name`, `source_url`, `source_type`, `enabled`, `last_checked_at` |
| **`monitoring_log`** | Audit trail of scheduled checks & errors | `id`, `source_id`, `check_time`, `status`, `details`, `discovered_codes_count` |

---

## Project Structure

```text
teyvat-codes/
├── README.md
├── .gitignore
├── backend/                        # Spring Boot + Maven backend
│   ├── pom.xml
│   └── src/main/java/com/teyvatcodes/
│       ├── config/                 # CORS, scheduler, and HTTP client config
│       ├── controller/             # REST endpoints
│       ├── dto/                    # API response & filter DTOs
│       ├── entity/                 # JPA entities
│       ├── exception/              # Global exception handler
│       ├── extractor/              # Code & reward extraction
│       ├── monitor/                # Modular SourceMonitor implementations
│       ├── parser/                 # Source content parsers
│       ├── repository/             # Spring Data JPA repositories
│       ├── scheduler/              # Scheduled monitoring & expiry jobs
│       ├── service/                # Business logic & deduplication
│       └── validator/              # Extraction & domain validation
└── frontend/                       # React + TypeScript + Tailwind UI
    ├── package.json
    └── src/
        ├── api/                    # Backend REST client
        ├── components/             # CodeCard, StatusBadge, filters, states
        ├── hooks/                  # Auto-refresh & search hooks
        ├── pages/                  # Home, Codes, and Code Details pages
        ├── types/                  # TypeScript models & enums
        └── utils/                  # Clipboard & date formatting helpers
```

---

## Configuration

All sensitive values are supplied via environment variables:

```env
# Backend (Spring Boot)
DB_URL=jdbc:mysql://localhost:3306/teyvat_codes
DB_USERNAME=your_mysql_user
DB_PASSWORD=your_mysql_password
CORS_ALLOWED_ORIGINS=http://localhost:5173
MONITOR_INTERVAL_MS=900000

# Frontend (React / Vite)
VITE_API_BASE_URL=http://localhost:8080/api
```

---

## Development Roadmap

- [ ] **Phase 1:** System architecture, automation strategy, folder structure, MySQL schema & local setup
- [ ] **Phase 2:** Frontend UI (React, TypeScript, Tailwind CSS)
- [ ] **Phase 3:** Backend REST APIs, layered architecture & MySQL integration
- [ ] **Phase 4:** Automated source monitoring, parsing, extraction & logging
- [ ] **Phase 5:** End-to-end frontend/backend integration & auto-refresh
- [ ] **Phase 6:** Testing, debugging, retries & reliability hardening
- [ ] **Phase 7:** Production deployment (GitHub, Vercel, Render & hosted MySQL)

---

## Disclaimer

Teyvat Codes is an independent, fan-made open-source project and is not affiliated with, endorsed by, or sponsored by HoYoverse or Cognosphere. All Genshin Impact trademarks belong to their respective owners. Always redeem codes exclusively on the [official HoYoverse redemption portal](https://genshin.hoyoverse.com/en/gift).

---

## License

This project is open-source under the [MIT License](LICENSE).
