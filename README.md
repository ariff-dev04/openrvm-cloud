# ♻️ OpenRVM Cloud v2.0 — Containerized Smart Waste & UCO IoT Platform

A cloud-native, microservices re-architecture of an IoT **Reverse Vending Machine (2-Bin Dry Recyclables)** and **Used Cooking Oil (UCO)** telemetry, fraud-audit, and merchant payout platform. Self-hosted on a hardened **Ubuntu Server 24.04 LTS** bare-metal homelab using **Docker Compose**, **Cloudflare Zero Trust Tunnels**, **NGINX**, **FastAPI**, **PostgreSQL 16**, **Redis 7**, and **Vue 3 (TypeScript)**.

---

## 🌐 Live Production Demo (`ariffzakaria.dev`)

> **Zero-Port-Forwarding Edge:** Hosted on bare-metal Ubuntu 24.04 LTS and exposed over HTTPS via a **Named Cloudflare Zero Trust Tunnel** using **TCP HTTP/2 (`--protocol http2`)** for ISP NAT stability.

* 📱 **User Recycler Mobile Web App:** [https://openrvm.ariffzakaria.dev/?portal=user](https://openrvm.ariffzakaria.dev/?portal=user)
  * *Quick Preview:* Tap **"Preview Pre-Seeded Demo Account (`ariff.ukm@gmail.com`)"** or test the full **Google Email + 1-Time Malaysian Phone OTP** binding flow (includes 1-click **PDPA Account & Data Deletion** on `/profile`).
* 🖥️ **Merchant Admin & Audit Platform:** [https://openrvm.ariffzakaria.dev/?portal=admin](https://openrvm.ariffzakaria.dev/?portal=admin)
  * *Recruiter Read-Only Sandbox:* Click **"Enter Recruiter Read-Only Demo (`demo@openrvm.my`)"** to inspect dashboards, Before/After camera snapshots, machine telemetry, and payout modals safely (`GUEST_AUDITOR` RBAC enforces `HTTP 403 Forbidden` on write endpoints).

---

## 🏛️ 1. System & Container Network Architecture

OpenRVM v2.0 enforces **strict Docker network segmentation**: `openrvm_db` and `openrvm_redis` reside exclusively on `openrvm_internal` with **zero host-exposed ports**, while application ports bind strictly to loopback (`127.0.0.1`).

```mermaid
flowchart TD
    subgraph External["🌍 Public Internet & Local LAN"]
        Recruiter["📱 Public User / Recruiter<br/>(https://openrvm.ariffzakaria.dev)"]
        LAN["💻 Homelab LAN Client<br/>(rvm.ariff.lab / admin.rvm.ariff.lab)"]
    end

    subgraph Edge["🛡️ Zero Trust Edge & Local Ingress (Ubuntu 24.04 LTS)"]
        CFEdge["☁️ Cloudflare Edge<br/>(TLS Termination & DDoS Protection)"]
        Tunnel["🔒 openrvm_tunnel<br/>(cloudflare/cloudflared)<br/>--protocol http2 (TCP)"]
        Pihole["🕳️ Pi-hole v6<br/>(Local DNS :53)"]
        NginxHost["🌐 Host NGINX :80<br/>(homelab_ingress)"]
    end

    subgraph AppTier["📦 Application Tier (homelab_ingress + openrvm_internal)"]
        UI["🎨 openrvm_ui (127.0.0.1:8085->80)<br/>Vue 3 + TS -> nginx:1.27-alpine<br/>Dynamic DNS 127.0.0.11"]
        API["⚡ openrvm_api (127.0.0.1:8000->8000)<br/>Python 3.12 FastAPI + Async Sync Worker"]
    end

    subgraph DataTier["🔐 Private Data & Hardware Tier (openrvm_internal only)"]
        PG[("🐘 openrvm_db (:5432 internal)<br/>PostgreSQL 16 Alpine + pgdata Volume")]
        Redis[("⚡ openrvm_redis (:6379 internal)<br/>Redis 7 Alpine: OTP TTL & SETNX Locks")]
        Sim["🤖 openrvm_simulator (127.0.0.1:8081)<br/>Mock Hardware Cloud (2-Bin RVM + UCO)"]
    end

    Recruiter -->|HTTPS :443| CFEdge
    CFEdge <==>|Outbound Encrypted HTTP/2 Tunnel| Tunnel
    Tunnel -->|HTTP :80| UI

    LAN -.->|DNS :53| Pihole
    LAN -->|HTTP :80| NginxHost
    NginxHost -->|homelab_ingress| UI

    UI -->|/api/* Reverse Proxy| API
    API -->|SQLAlchemy psycopg2| PG
    API -->|OTP 300s TTL & SETNX| Redis
    API -->|MD5 Auth + 8s Polling| Sim
```

---

## 🗄️ 2. Database Schema (PostgreSQL 16 ERD)

The schema separates **Approved Points (`points_balance`)** from **Escrow Pending Points (`pending_points`)**, stores Before/After camera snapshot URLs for fraud auditing, and enforces **1-to-1 Email-to-Phone identity binding (`HTTP 409 Conflict`)**.

```mermaid
erDiagram
    users_v2 {
        int id PK
        string google_email UK "Bound Google Email"
        string phone UK "Primary Hardware Kiosk ID (+60)"
        string nickname
        string avatar_url
        string card_code "Bound Physical RFID Card"
        float points_balance "Approved & Withdrawable Points"
        float pending_points "Escrow Points Awaiting Admin Audit"
        float total_recycled_kg "Verified Lifetime Weight"
        boolean is_verified "Redis 4-Digit OTP Verified"
    }

    submissions_v2 {
        int put_id PK "Hardware Transaction ID"
        string phone FK "Links to users_v2.phone"
        string user_name
        string device_no "RVM-SK-001 or UCO-SK-001"
        string station_name "Unified 2-in-1 Station Name"
        string device_type "DRY_2BIN or UCO_OIL"
        string rubbish_type "Plastic & Can, Paper, Used Cooking Oil"
        float rate_per_kg "Points per KG"
        float prev_bin_weight_kg "Before State Weight"
        float bin_position_weight_kg "After State Weight"
        float submitted_weight_kg "Calculated Delta Weight"
        float verified_weight_kg "Admin Corrected Weight (Nullable)"
        string snapshot_urls "before_url,after_url (NULL for UCO)"
        float points_awarded
        string audit_status "PENDING | VERIFIED | REJECTED"
        string created_at
    }

    withdrawals_v2 {
        int id PK
        string phone FK "Links to users_v2.phone"
        string user_name
        float amount_points "100 pts = RM 1.00"
        float amount_rm "Min RM 5.00 / Max RM 200.00"
        string bank_name "Maybank, CIMB, TnG, etc."
        string account_no
        string account_holder_name "Full Name per IC"
        string status "PENDING | PAID | REJECTED"
        string created_at
    }

    cleaning_logs_v2 {
        int id PK
        string device_no
        string station_name
        string collector_name
        float collected_weight_kg
        string cleaned_at
    }

    admin_users_v2 {
        int id PK
        string email UK
        string full_name
        string role "SUPER_ADMIN | OPERATOR | FINANCE | GUEST_AUDITOR"
        string password_hash "SHA-256"
        boolean is_active
        string created_at
    }

    users_v2 ||--o{ submissions_v2 : "submits recyclables (phone)"
    users_v2 ||--o{ withdrawals_v2 : "requests payouts (phone)"
```

---

## 🔄 3. Idempotent Hardware Sync & Delayed Point Escrow Flow

```mermaid
sequenceDiagram
    actor User as 📱 Recycler (Mobile App)
    participant Sim as 🤖 Hardware Simulator
    participant Worker as ⚡ FastAPI Sync Worker
    participant Redis as ⚡ Redis 7
    participant DB as 🐘 PostgreSQL 16
    actor Admin as 🖥️ Merchant Admin

    User->>Sim: Scans QR & drops 1.25kg Plastic (RVM-SK-001)
    Sim->>Sim: Computes delta weight & captures Before/After URLs
    Worker->>Sim: Polls /api/open/v1/put (MD5 Auth Header)
    Worker->>Redis: SETNX processed_put_v2:{put_id}
    alt Already Processed
        Redis-->>Worker: 0 (Skip to prevent double payout)
    else New Transaction
        Redis-->>Worker: 1 (Idempotency lock acquired)
        Worker->>DB: Insert submissions_v2 (audit_status = PENDING)
        Worker->>DB: Credit users_v2.pending_points (+62.5 pts)
    end
    Admin->>DB: Reviews Before/After Photos & Approves/Corrects Weight
    DB->>DB: Moves pending_points -> points_balance & updates total_recycled_kg
    User->>DB: Requests Bank Withdrawal (Min RM 5.00) -> Admin Marks PAID
```

---

## 🔌 4. REST API Surface (17 Endpoints)

| Domain | Method & Endpoint | Purpose & Guard |
|---|---|---|
| **Auth & PDPA** | `POST /api/auth/google-check` | Returning-user direct sign-in lookup |
| **Auth & PDPA** | `POST /api/auth/send-otp` | 1-to-1 email/phone conflict check (`HTTP 409`) + Redis OTP |
| **Auth & PDPA** | `POST /api/auth/verify-otp` | Validates 4-digit Redis OTP (300s TTL) |
| **Auth & PDPA** | `DELETE /api/auth/account/{phone}` | Cascading PDPA user & transaction purge |
| **Recycler App** | `GET /api/stations` | Aggregates 2-in-1 Dry RVM + UCO telemetry & GPS coordinates |
| **Recycler App** | `GET /api/user/{phone}/dashboard` | Returns profile, history, and withdrawal status (`404` if purged) |
| **Recycler App** | `POST /api/simulator/drop` | Triggers simulated kiosk drop with delta-weight & snapshots |
| **Recycler App** | `POST /api/user/withdraw` | Creates bank payout request (min 500 pts / RM 5.00) |
| **Merchant Admin** | `POST /api/admin/login` | RBAC authentication (`SUPER_ADMIN` / `GUEST_AUDITOR`) |
| **Merchant Admin** | `GET /api/admin/overview` | Aggregated KPIs, submissions, withdrawals, users, waste logs |
| **Merchant Admin** | `GET /api/admin/accounts` | Lists admin accounts & roles |
| **Merchant Admin** | `POST /api/admin/accounts` | Creates admin account *(Write-Guarded)* |
| **Merchant Admin** | `DELETE /api/admin/accounts/{id}` | Removes admin account *(Write-Guarded)* |
| **Merchant Admin** | `POST /api/admin/submissions/force-sync` | Manually triggers immediate hardware sync cycle |
| **Merchant Admin** | `POST /api/admin/submissions/{id}/audit` | Approves, weight-corrects, or rejects submission *(Write-Guarded)* |
| **Merchant Admin** | `POST /api/admin/withdrawals/{id}/audit` | Marks withdrawal `PAID` or `REJECTED` *(Write-Guarded)* |
| **Merchant Admin** | `POST /api/admin/machines/{no}/toggle-maintenance` | Toggles kiosk maintenance mode *(Write-Guarded)* |

---

## 🛠️ 5. Engineering & Troubleshooting Highlights

* **Zero Trust NAT Resilience (`910b290`):** Resolved intermittent tunnel disconnects under consumer ISP CGNAT by forcing `cloudflared` onto **TCP HTTP/2 (`--protocol http2`)** instead of UDP QUIC.
* **Dynamic Container DNS (`nginx-spa.conf`):** Prevented NGINX `502 Bad Gateway` stale-IP caching after API rebuilds by configuring Docker's embedded DNS resolver (`resolver 127.0.0.11 valid=10s`).
* **Idempotent Polling & Concurrency:** Eliminated duplicate payouts via Redis `SETNX` locks and fixed a client-polling account-resurrection race condition via `onUnmounted` timer cleanup + backend `HTTP 404` enforcement.
* **Clean Modular Architecture:** 3-tier layered FastAPI backend (`core/`, `models/`, `schemas/`, `services/`, `api/`) paired with a feature-based Vue 3 + TypeScript SPA (`auth/`, `recycler/views/`, `admin/tabs/`).

---

## 🚀 6. Quick Start (Homelab Deployment)

```bash
# 1. Clone repository and configure locked-down secrets
git clone https://github.com/ariff-dev04/openrvm-cloud.git
cd openrvm-cloud
cp .env.example .env
chmod 600 .env

# 2. Ensure shared ingress network exists and launch stack
docker network create homelab_ingress 2>/dev/null || true
docker compose up -d --build

# 3. Verify container health
docker compose ps
curl -s http://127.0.0.1:8085/api/health
```
