# AD-PKI

> Open-Source-PKI-Verwaltungsplattform für private und interne Zertifikatsinfrastrukturen.

[![Latest release](https://img.shields.io/github/v/release/alid-it/AD-PKI?label=release&color=blue&sort=semver)](https://github.com/alid-it/AD-PKI/releases/latest)
[![Vue 3](https://img.shields.io/badge/Vue-3-42b883)](https://vuejs.org/)
[![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20)](https://laravel.com/)
[![Go](https://img.shields.io/badge/Go-1.26-00ADD8)](https://go.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-336791)](https://www.postgresql.org/)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](../LICENSE)

🇬🇧 [English](../README.md) · 🇩🇪 Deutsch

AD-PKI ist eine Open-Source-Plattform zum Betrieb einer privaten oder internen Public-Key-Infrastruktur (PKI). Sie ermöglicht die Ausstellung, Verwaltung und Sperrung von Zertifikaten sowie den Betrieb eines ACME-Servers und die Bereitstellung von CRL-, OCSP- und Timestamping-Diensten für die eigene Infrastruktur.

Dieses Repository ist der zentrale Überblick und Dokumentationshub des Projekts. Es enthält keinen Anwendungscode und dient als Einstiegspunkt für die Architekturdokumentation und die unabhängig gepflegten Komponenten-Repositories.

## Installationsanleitung

Informationen zu Debian-13-Systemanforderungen, Paketinstallation, CA-Vorbereitung und Erstkonfiguration finden Sie in der [AD-PKI-Installationsanleitung](https://adpki.de/docs/de/).

## Funktionen

- Verwaltung von Root- und Intermediate-CAs einschließlich Import und Kettenvalidierung
- Ausstellung von TLS-, Client-Auth- und Code-Signing-Zertifikaten
- CSR-Upload oder serverseitige CSR- und Schlüsselerzeugung
- ACME-v2-Server (RFC 8555)
- Validierung von HTTP-01- und DNS-01-Challenges
- Ausstellung von Wildcard-Zertifikaten via DNS-01
- Zertifikatssperrlisten (CRL)
- OCSP-Responder
- RFC-3161-Zeitstempelautorität (TSA)
- Rollenbasierte Zugriffskontrolle (RBAC) mit granularen Berechtigungen
- Teams und Mandantentrennung
- Audit-Logging sicherheitsrelevanter Aktionen
- Benachrichtigungen via Mail, Webhook und Telegram
- Echtzeit-Updates via WebSocket (Reverb)
- Öffentliche Dokumentation für jede Komponente

## Architektur

AD-PKI trennt die Zuständigkeiten klar zwischen seinen Komponenten: Das Frontend stellt die Benutzeroberfläche dar und kommuniziert mit der API, das Backend verwaltet Richtlinien und Metadaten, und der CA-Dienst ist die einzige Komponente, die mit privatem Schlüsselmaterial arbeitet.

```text
                         ┌────────────────────┐
        Browser  ──────► │  AD-PKI Frontend   │
                         │  (Vue 3 SPA)       │
                         └─────────┬──────────┘
                                   │ REST + WebSocket
                                   ▼
        ACME Clients  ──────► ┌────────────────────┐
        (certbot, acme.sh)    │  AD-PKI Backend    │
                              │  (Laravel API)     │
                              └─────────┬──────────┘
                                   │           │
                                   ▼           ▼
                          ┌──────────────┐ ┌─────────────────┐
                          │ PostgreSQL   │ │  AD-PKI CA      │
                          │ (metadata,   │ │  (Go service)   │
                          │  RBAC, audit)│ │                 │
                          └──────────────┘ │  X.509 signing  │
                                           │  ACME (RFC 8555)│
                                           │  CRL / OCSP     │
                                           │  TSA (RFC 3161) │
                                           └─────────────────┘
```

- **AD-PKI Frontend** ist eine reine UI-Schicht ohne Geschäftslogik oder kryptografische Operationen.
- **AD-PKI Backend** ist für Authentifizierung, RBAC, Richtlinienentscheidungen, Audit-Logging und Benachrichtigungen verantwortlich. Es vermittelt zwischen Frontend, ACME-Clients und CA-Dienst, führt selbst aber keine Signierung durch.
- **AD-PKI CA** ist die einzige Komponente, die CA-Schlüsselmaterial besitzt. Sie signiert Zertifikate und bedient die ACME-, CRL-, OCSP- und RFC-3161-Endpunkte.
- **PostgreSQL** speichert Benutzer, Rollen und Berechtigungen, Teams, Zertifikatsmetadaten, Audit-Logs und Einstellungen.
- **ACME-Clients** wie certbot und acme.sh verwenden die standardmäßigen ACME-v2-Endpunkte des CA-Dienstes zur automatisierten Ausstellung.
- **CRL, OCSP und TSA** werden vom CA-Dienst bereitgestellt und in der Regel über das Backend weitergeleitet.

## Komponenten

### AD-PKI Frontend

Vue-3-Weboberfläche für Zertifikate, CAs, ACME, Benutzer und Audit-Logs.

- Vue 3 mit Composition API
- TypeScript im Strict Mode
- Vite
- Zertifikatsverwaltung und CA-Administration
- Verwaltung von ACME-Konten und -Domains
- Benutzer, Rollen, Teams und Audit-Logs
- Echtzeit-Updates via WebSocket mit Laravel Echo und Reverb
- Mehrsprachigkeit

[AD-PKI Frontend ansehen →](https://github.com/alid-it/AD-PKI-Frontend)

### AD-PKI Backend

Laravel-13-API für Authentifizierung, RBAC, Zertifikats-Workflows, Audit und Benachrichtigungen.

- Laravel 13, PHP 8.4 und PostgreSQL
- REST API und Authentifizierung mit Sanctum
- RBAC, Audit-Logging und Verwaltung von Einstellungen
- Verwaltung von ACME-Konten und -Domains
- CRL-, OCSP- und TSA-Proxying
- Benachrichtigungen via Mail, Webhook und Telegram
- Echtzeit-Broadcasting mit Reverb
- Delegation aller kryptografischen Operationen an den CA-Dienst

[AD-PKI Backend ansehen →](https://github.com/alid-it/AD-PKI-Backend)

### AD-PKI CA

Go-Dienst für X.509-Signierung, ACME, OCSP, CRL und RFC-3161-Timestamping.

- X.509-Zertifikatssignierung für TLS, Client-Authentifizierung und Code-Signing
- ACME-v2-Server (RFC 8555) mit Unterstützung für HTTP-01- und DNS-01-Challenges
- OCSP-Responder und CRL-Erzeugung
- RFC-3161-Zeitstempelautorität
- Zustandslose Richtlinienverarbeitung; Ausstellungseinstellungen und Sperrdaten werden vom Backend bezogen

[AD-PKI CA ansehen →](https://github.com/alid-it/AD-PKI-CA)

## Repositories

| Repository | Zweck | Version | Status |
| :--- | :--- | :--- | :--- |
| [AD-PKI](https://github.com/alid-it/AD-PKI) | Zentraler Überblick und Dokumentation | [![release](https://img.shields.io/github/v/release/alid-it/AD-PKI?label=&color=blue&sort=semver)](https://github.com/alid-it/AD-PKI/releases/latest) | Aktiv |
| [AD-PKI-Frontend](https://github.com/alid-it/AD-PKI-Frontend) | Vue-3-Weboberfläche | [![release](https://img.shields.io/github/v/release/alid-it/AD-PKI-Frontend?label=&color=blue&sort=semver)](https://github.com/alid-it/AD-PKI-Frontend/releases/latest) | Aktiv |
| [AD-PKI-Backend](https://github.com/alid-it/AD-PKI-Backend) | Laravel API und Verwaltungsschicht | [![release](https://img.shields.io/github/v/release/alid-it/AD-PKI-Backend?label=&color=blue&sort=semver)](https://github.com/alid-it/AD-PKI-Backend/releases/latest) | Aktiv |
| [AD-PKI-CA](https://github.com/alid-it/AD-PKI-CA) | Go-basierter Certification-Authority-Dienst | [![release](https://img.shields.io/github/v/release/alid-it/AD-PKI-CA?label=&color=blue&sort=semver)](https://github.com/alid-it/AD-PKI-CA/releases/latest) | Aktiv |
| [AD-PKI-Debian-Installer](https://github.com/alid-it/AD-PKI-Debian-Installer) | Debian-basierter Installer für den gesamten Stack | [![tag](https://img.shields.io/github/v/tag/alid-it/AD-PKI-Debian-Installer?label=&color=blue&sort=semver)](https://github.com/alid-it/AD-PKI-Debian-Installer/tags) | Aktiv |

## Sicherheit

> [!WARNING]
> AD-PKI verwaltet sicherheitskritische Infrastruktur, darunter private Schlüssel, Zertifikatsausstellung und Sperrung. Prüfen Sie den Code und Ihre Deployment-Konfiguration sorgfältig, bevor Sie AD-PKI in Produktion einsetzen.

- Checken Sie niemals `.env`-Dateien oder privates Schlüsselmaterial in ein Repository ein.
- Setzen Sie in Produktionsumgebungen immer `CA_TOKEN`. Ohne diesen sind die administrativen Endpunkte des CA-Dienstes unauthentifiziert.
- Schützen Sie privates CA-Schlüsselmaterial auf der Festplatte durch restriktive Dateisystemberechtigungen und Zugriffskontrollen.
- Das Backend signiert Zertifikate nicht direkt. Alle kryptografischen Operationen werden an den CA-Dienst delegiert.
- Betreiben Sie öffentlich zugängliche Deployments hinter TLS und einem vertrauenswürdigen Reverse-Proxy.

Melden Sie sicherheitsrelevante Erkenntnisse verantwortungsvoll den Maintainern und nicht über ein öffentliches Issue.

## Projektstatus

AD-PKI ist öffentlich veröffentlicht. Die aktuelle Version ist [![Latest release](https://img.shields.io/github/v/release/alid-it/AD-PKI?label=release&color=blue&sort=semver)](https://github.com/alid-it/AD-PKI/releases/latest).

Die zentralen PKI-Komponenten sind implementiert, darunter ACME-basierte Zertifikatsausstellung, OCSP-Responder, CRL-Erzeugung und RFC-3161-Timestamping. AD-PKI ist für selbst gehostete interne PKI-Umgebungen, Laborumgebungen, Homelabs sowie kleine bis mittlere Infrastruktur-Setups vorgesehen.

Vor dem Einsatz in produktiven Umgebungen sollten das Deployment-Modell, die Schlüsselspeicherung, die Backup-Strategie, die Zugriffskontrollen und die Prozesse rund um den Zertifikatslebenszyklus sorgfältig geprüft werden.

| Initiative | Status |
| :--- | :--- |
| Erstes öffentliches Release | Verfügbar |
| Zentrale PKI-Funktionalität | Verfügbar |
| ACME-basierte Zertifikatsausstellung | Verfügbar |
| OCSP-Responder | Verfügbar |
| CRL-Erzeugung | Verfügbar |
| RFC-3161-Timestamping | Verfügbar |
| Debian-Installer für vereinfachtes Deployment | Verfügbar |
| Dokumentation zur Produktionshärtung | Geplant |

Beiträge, Issues und Feedback sind in den jeweiligen Komponenten-Repositories willkommen.

## Lizenz

AD-PKI und alle Kernkomponenten stehen unter der **GNU Affero General Public License v3.0 (AGPLv3)**. Den vollständigen Lizenztext finden Sie unter [LICENSE](../LICENSE).
