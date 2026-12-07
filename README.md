<div align="center">
  <br />
  <a href="https://oauth2.chuongminh.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/CM_logo_v2_white_1080.png" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/CM_logo_v2_coral_1080.png" />
      <img alt="CMSSO — Chương Minh Studio Single Sign-On" src="./assets/CM_logo_v2_coral_1080.png" width="112" />
    </picture>
  </a>

  <h1>CMSSO</h1>
  <p><strong>Unified Enterprise Single Sign-On, OAuth2 Identity Gateway &amp; Hardware-Backed Mobile Authenticator</strong></p>
  <p><em>Hệ thống Đăng nhập Một lần (SSO), Cổng định danh OAuth2 &amp; Ứng dụng Xác thực Đa lớp của Chương Minh Studio</em></p>

  <p>
    <a href="https://oauth2.chuongminh.com"><img src="https://img.shields.io/badge/Portal-oauth2.chuongminh.com-C96442?style=for-the-badge" alt="OAuth2 Portal" /></a>
    <a href="https://chuongminh.com/sso"><img src="https://img.shields.io/badge/Website-chuongminh.com%2Fsso-1F1E1D?style=for-the-badge" alt="Official Website" /></a>
    <img src="https://img.shields.io/badge/Mobile-v1.5.0%20%E2%80%A2%20Android%2016KB-2F855A?style=for-the-badge&logo=googleplay&logoColor=white" alt="Android 16KB Ready" />
    <img src="https://img.shields.io/badge/Languages-6%20Locales%20(RTL)-0E7490?style=for-the-badge" alt="6 Languages" />
    <img src="https://img.shields.io/badge/Security-2FA%20%E2%80%A2%20Passkey%20%E2%80%A2%20HMAC--SHA256-9E4B2E?style=for-the-badge" alt="Security" />
  </p>

  <p>
    <a href="#overview">Overview</a> •
    <a href="#key-capabilities">Key Capabilities</a> •
    <a href="#architecture">Architecture</a> •
    <a href="#quick-integration">Quick Integration</a> •
    <a href="#mobile-authenticator">Mobile App</a> •
    <a href="#security-model">Security</a> •
    <a href="./docs/OAUTH2_INTEGRATION.md">Integration Docs</a>
  </p>
</div>

---

## Overview

**CMSSO** is the centralized identity and access management (IAM) platform built by **Chương Minh Studio** to unify authentication across web applications, desktop studios, partner services, and mobile apps under a single zero-friction identity.

Designed with a high-throughput **Go** identity engine, **PostgreSQL + Redis** session architecture, **PHP 8** editorial web portals, and a **Flutter** hardware-backed mobile companion, CMSSO eliminates fragmented passwords while enforcing strict security boundaries across every sign-in surface.

> **Repository Scope:** This public repository hosts the official **CMSSO product overview, architecture specifications, partner integration guides, and security documentation**. Production server, admin portal, and mobile app source codes are maintained in private repositories.

---

## Key Capabilities

| Pillar | Capabilities |
| :--- | :--- |
| **Smart 1-Click OAuth2 Flow** | Single active account enters partner apps immediately in **1 click** via verified HTTP 302 redirect; multiple active browser sessions automatically open the multi-account vault chooser (`prompt=select_account` supported). |
| **Passwordless PC QR Sign-In** | Scan a desktop QR code from the CMSSO mobile app, inspect the requesting PC device & IP address, and approve or decline in real time over WebSocket + REST verification. |
| **Multi-Layer Protection** | TOTP **2FA** (Google Authenticator / Authy) with emergency email recovery, **WebAuthn / Passkey**, **Android Keystore ECDSA** hardware biometric sign-in, and new-device OTP verification. |
| **Multi-Partner Governance** | Centralized Admin policy toggle to control ecosystem openness, paired with strict backend `ADM_ACCOUNT_EMAIL` allowlist enforcement and per-app `allowed_hosts` & OAuth scope governance. |
| **Smart Storage & Chunked Media** | Resilient **384 KB chunked upload** architecture (immune to strict 1 MB reverse-proxy limits) with automatic **`Cloudflare R2 → Amazon S3 → Local`** fallback and magic-byte verification. |
| **Real-Time Webhook Revocation** | Instant **HMAC-SHA256** signed webhooks notifying partner services whenever a user is suspended, revoked, or updates identity state. |
| **Global 6-Language Localization** | Native translations across **Vietnamese (`vi`), English (`en`), Simplified Chinese (`zh`), Japanese (`ja`), Korean (`ko`), and Arabic (`ar` with full RTL layout)**. |

---

## Architecture

### System Topology

```mermaid
flowchart LR
    subgraph Clients["Client Surfaces"]
        Partner["Partner Web / Desktop Apps"]
        Portal["OAuth2 Web Portal<br/>oauth2.chuongminh.com"]
        Mobile["CMSSO Mobile App<br/>Flutter • Android 16 KB"]
        Admin["Admin &amp; Developer Consoles"]
    end

    subgraph Core["CMSSO Identity Engine (Go)"]
        API["REST &amp; WebSocket Gateway<br/>JWT • OAuth2 • QR • Biometric"]
        Policy["Policy &amp; Scope Guard<br/>allowed_hosts • Multi-Partner"]
        Storage["Smart Media Pipeline<br/>R2 → S3 → Local Fallback"]
        Webhook["HMAC-SHA256<br/>Event Dispatcher"]
    end

    subgraph Data["Persistence &amp; Cache"]
        PG[("PostgreSQL 16<br/>Identities • Apps • Grants • Logs")]
        RD[("Redis<br/>QR Sessions • OTP • Rate Limit")]
    end

    Partner <-->|"OAuth2 Redirect / Bearer Verify"| Portal
    Partner <-->|"GET /api/profile/me"| API
    Portal <--> API
    Mobile <-->|"JWT + ECDSA Biometric + QR"| API
    Admin <-->|"Admin Auth + Chunked Uploads"| API
    API <--> Policy
    API <--> Storage
    API --> Webhook -->|"Signed Revocation Events"| Partner
    API <--> PG
    API <--> RD
```

### Smart 1-Click vs. Multi-Account OAuth2 Flow

```mermaid
sequenceDiagram
    actor User
    participant Partner as Partner Website
    participant Portal as CMSSO OAuth2 Portal
    participant Engine as CMSSO Go Engine

    User->>Partner: Click "Sign in with CMSSO"
    Partner->>Portal: Redirect (?client_id, redirect_uri, state, response_mode=fragment)
    Portal->>Engine: Validate client_id + redirect_uri against allowed_hosts
    alt Exact 1 active session in browser vault (and no prompt=select_account)
        Portal-->>Partner: Instant HTTP 302 (#sso_token=...&state=...)
    else 2+ active sessions or signed out
        Portal->>User: Show Account Chooser / Sign-In (Password, 2FA, QR, Passkey)
        User->>Portal: Select or authenticate account
        Portal-->>Partner: Redirect (#sso_token=...&state=...)
    end
    Partner->>Partner: Strip URL fragment & verify CSRF state (constant-time)
    Partner->>Engine: GET /api/profile/me (Authorization: Bearer sso_token)
    Engine-->>Partner: Verified User Identity (id, username, email, role, status)
```

---

## Quick Integration

Partner applications integrate CMSSO in **three straightforward steps**: redirect to `oauth2.chuongminh.com`, capture the token safely in your callback, and verify the session server-to-server.

### 1. Redirect Users to Sign In

```text
https://oauth2.chuongminh.com/?client_id=<YOUR_CLIENT_ID>&redirect_uri=<CALLBACK_URI>&state=<CSRF_STATE>&response_mode=fragment
```

> Append `&prompt=select_account` whenever you want to force the account picker even if only one session is active.

### 2. Verify Token Server-to-Server

```bash
curl -sS https://api.l.lc/sso/api/profile/me \
  -H "Authorization: Bearer <SSO_TOKEN>"
```

```json
{
  "id": 1024,
  "username": "minhchuong",
  "email": "user@example.com",
  "full_name": "Chuong Minh",
  "avatar_url": "https://sso.chgm.in/avatars/u1024.webp",
  "role": "user",
  "status": "active",
  "two_factor_enabled": true
}
```

### 3. Verify Signed Webhooks (HMAC-SHA256)

Every revocation or account-status webhook includes `X-CMSSO-Signature`. Always validate using a constant-time comparison before mutating local sessions.

- Full Web / PHP 8 / Go / JS integration guide → **[docs/OAUTH2_INTEGRATION.md](./docs/OAUTH2_INTEGRATION.md)**
- Full HMAC-SHA256 webhook verification guide → **[docs/WEBHOOK_SECURITY.md](./docs/WEBHOOK_SECURITY.md)**

---

## Mobile Authenticator

The **CMSSO Mobile Companion** (`com.chuongminh.sso`, currently **v1.5.0+16**) brings seamless desktop login and real-time account protection to Android devices:

- **Instant PC QR Sign-In:** Live camera scanner (ML Kit Unbundled), gallery QR scan, and manual 32-char session verification with strict trusted-host validation.
- **Hardware-Backed Biometric Unlock:** Private ECDSA `secp256r1` keys are generated inside **Android Keystore** and never leave the secure hardware enclave; session JWTs are encrypted at rest with **AES-256-GCM**.
- **Security Activity & Alerts:** Real-time paginated login audit logs (device, IP, location, auth method), trusted device & passkey revocation, and filterable security alerts.
- **Connected Apps Hub:** Inspect authorized ecosystem apps, unlink access safely, and manage existing app credentials with confirmation safeguards.
- **Google Play 16 KB Memory Page Size Ready:** Compiled with AGP 9.0, R8 full obfuscation, and verified 16 KB / 64 KB ELF alignment across all 64-bit native libraries (`arm64-v8a`, `x86_64`).

| Language | Code | Direction | Coverage |
| :--- | :---: | :---: | :---: |
| Tiếng Việt | `vi` | LTR | 100% (305 keys) |
| English | `en` | LTR | 100% (305 keys) |
| 简体中文 | `zh` | LTR | 100% (305 keys) |
| 日本語 | `ja` | LTR | 100% (305 keys) |
| 한국어 | `ko` | LTR | 100% (305 keys) |
| العربية | `ar` | **RTL** | 100% (305 keys) |

Read full mobile specifications → **[docs/MOBILE_APP.md](./docs/MOBILE_APP.md)**

---

## Security Model

CMSSO is engineered with defense-in-depth across every trust boundary:

- **Strict Redirect Validation:** Every OAuth2 request validates `redirect_uri` against the app's exact `allowed_hosts` allowlist on the backend — open-redirect fallbacks are strictly forbidden.
- **Fragment-First Token Transport:** Supports `response_mode=fragment` (`#sso_token=...`) so bearer tokens never leak into server access logs or HTTP `Referer` headers.
- **Hardware-Isolated Mobile Secrets:** Private biometric signing keys never cross the Flutter/Android platform channel; sessions are encrypted in `AES/GCM/NoPadding` backed by Android Keystore.
- **Abuse & Brute-Force Controls:** IP reputation screening, per-IP registration quotas, Cloudflare Turnstile verification, and progressive login throttling.
- **Media Upload Hardening:** Server-side magic-byte inspection, MIME/extension allowlisting, traversal guards, `X-Content-Type-Options: nosniff`, and PHP execution disabled in local upload directories.

To report a security issue, please review **[SECURITY.md](./SECURITY.md)**.

---

## Links & Support

| Resource | Endpoint / Contact |
| :--- | :--- |
| **OAuth2 Sign-In Portal** | [https://oauth2.chuongminh.com](https://oauth2.chuongminh.com) |
| **Official Overview** | [https://chuongminh.com/sso](https://chuongminh.com/sso) |
| **Technical & Partner Support** | `support@chgm.in` |
| **Organization** | **Chương Minh Studio** |

---

<div align="center">
  <sub>© 2026 Chương Minh Studio. All rights reserved.</sub>
</div>
