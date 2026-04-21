# Documentation Playbook

> Einheitlicher Rahmen für die Dokumentation von beliebigen Applikationen jeglicher Art in einer heterogenen IT-Landschaft ohne vorhandenes Know-How.

## Dokumentations-Qualität (Header)

| Metrik | Status | Anmerkung |
|--------|--------|-----------|
| **Vollständigkeit** | 🟡 Teilweise | ~40% der Systeme erfasst, Schnittstellen-Doku lückenhaft |
| **Aktualität** | 🟡 Gemischt | Aktive Systeme aktuell, Legacy-Systeme veraltet/unklar |
| **Verifizierbarkeit** | 🔴 Schwach | Wenige Code-Referenzen, kaum automatisierte Extraktion |
| **Knowledge Gaps** | 🟡 Bekannt | Liste siehe [Knowledge Gaps](#knowledge-gaps) unten |

**Legende:** 🟢 Gut / 🟡 Teilweise / 🔴 Schwach

## Zweck

Dieses Playbook stellt sicher, dass alle Code-Analysen zu **einheitlicher, vergleichbarer und umfassender Dokumentation** führen – von High-Level-Systemzusammenhängen bis zur internen Funktionsweise einzelner Komponenten.

---

## 1. Dokumentationsstruktur

### 1.1 Verzeichnishierarchie

```
documentation/
├── 00-landscape-overview/          # Gesamtlandschaft
│   ├── system-context-diagram.md
│   ├── data-flow-overview.md
│   └── integration-matrix.md
│
├── 01-systems/                     # Einzelsysteme (120x)
│   └── {system-id}/
│       ├── 00-system-profile.md
│       ├── 01-architecture/
│       │   ├── component-diagram.md
│       │   ├── deployment-view.md
│       │   └── data-model.md
│       ├── 02-interfaces/
│       │   ├── incoming-apis.md
│       │   ├── outgoing-apis.md
│       │   ├── events-messaging.md
│       │   └── file-interfaces.md
│       ├── 03-internals/
│       │   ├── code-structure.md
│       │   ├── key-modules.md
│       │   ├── business-logic.md
│       │   └── configuration.md
│       ├── 04-operations/
│       │   ├── build-deployment.md
│       │   ├── runtime-behavior.md
│       │   └── monitoring-logging.md
│       └── 05-analysis-notes/
│           ├── findings.md
│           ├── risks.md
│           └── open-questions.md
│
├── 02-cross-cutting/               # Querschnittliche Themen
│   ├── security-overview.md
│   ├── data-governance.md
│   ├── common-libraries.md
│   └── shared-infrastructure.md
│
└── 99-templates/                   # Wiederverwendbare Templates
    ├── system-profile-template.md
    ├── api-spec-template.md
    └── analysis-checklist.md
```

---

## 2. Analyse-Workflow

### 2.1 Phasenmodell

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Phase 1       │───▶│   Phase 2       │───▶│   Phase 3       │
│   Discovery     │    │   Structure     │    │   Deep Dive     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
       │                      │                      │
       ▼                      ▼                      ▼
• Was ist das?           • Architektur           • Code-Analyse
• Technologie-Stack      • Schnittstellen        • Business-Logik
• Laufzeitstatus         • Datenflüsse           • Edge Cases
• Erste Kontakte         • Abhängigkeiten        • Konfiguration
```

### 2.2 Phase 1: Discovery (2-4h pro System)

**Ziel:** Grundverständnis und Einordnung

| Checkpunkt | Output |
|------------|--------|
| Repository-Struktur analysieren | Verzeichnisbaum |
| Build-System identifizieren | Build-Tool, Dependencies |
| Laufzeit-Status prüfen | Prod/Staging/Dev? Erreichbar? |
| Technologie-Stack erfassen | Sprachen, Frameworks, DBs |
| Entry Points finden | Main-Methoden, Server-Ports |
| Konfigurationsquellen | Env-Vars, Config-Files |

**Wichtige Fragen:**
- Ist das System aktiv in Produktion?
- Gibt es Monitoring/Logs?
- Wer nutzt das System (intern/extern)?
- Gibt es Dokumentation (auch veraltete)?

### 2.3 Phase 2: Structure (4-8h pro System)

**Ziel:** Architektur und Schnittstellen verstehen

**2.3.1 Komponentendiagramm erstellen**
- Hauptkomponenten identifizieren
- Schichtenarchitektur abbilden
- Externe Abhängigkeiten markieren

**2.3.2 Schnittstellenkatalog**

Für jede eingehende Schnittstelle:
```yaml
interface:
  id: API-001
  type: REST/GraphQL/SOAP/gRPC/JMS/File/etc.
  consumer: {system-id oder extern}
  endpoint: /api/v1/resource
  protocol: HTTPS
  auth: OAuth2/Basic/API-Key/None
  frequency: real-time/batch/hourly/daily
  criticality: high/medium/low
```

Für jede ausgehende Schnittstelle:
```yaml
interface:
  id: OUT-001
  type: REST/Database/MessageQueue/File/etc.
  provider: {system-id oder extern}
  purpose: "Was wird damit erreicht?"
  coupling: tight/loose
  fallback: "Verhalten bei Ausfall?"
```

**2.3.3 Datenmodell**
- Hauptentitäten identifizieren
- Beziehungen abbilden
- Datenflüsse zwischen Systemen

### 2.4 Phase 3: Deep Dive (variable Dauer)

**Ziel:** Interne Funktionsweise verstehen

**Code-Analyse-Fokus:**
1. **Kern-Geschäftslogik** – Wo werden die wichtigen Entscheidungen getroffen?
2. **Transaktionsgrenzen** – Was passiert atomar?
3. **Fehlerbehandlung** – Wie geht das System mit Fehlern um?
4. **Nebeneffekte** – Side Effects, Async-Verarbeitung
5. **Security-relevanter Code** – Auth, Autorisierung, Validierung

**Anti-Patterns dokumentieren:**
- Hardcoded Werte
- Zirkuläre Abhängigkeiten
- Gott-Klassen/Methoden
- Fehlende Transaktionsgrenzen
- Synchroner Aufruf von externen Systemen ohne Timeout

---

## 3. Standardisierte Dokumentationselemente

### 3.1 System-Profile (pro System)

```markdown
# System: {Name}

## Metadaten
| Attribut | Wert |
|----------|------|
| System-ID | SYS-001 |
| Status | active/deprecated/dormant |
| Criticality | business-critical/important/supporting |
| Owner | {Team/Bereich} |
| Last-Analyzed | YYYY-MM-DD |

## Zweck (1-2 Sätze)
Was macht dieses System? Für wen?

## Technologie-Stack
- Language: {Java/Node/Python/etc.}
- Framework: {Spring/Express/Django/etc.}
- Database: {PostgreSQL/MongoDB/etc.}
- Runtime: {Docker/VM/Bare Metal/K8s}

## Schnittstellen-Übersicht
| Richtung | Anzahl | Kritisch |
|----------|--------|----------|
| Eingehend | 5 | 2 |
| Ausgehend | 3 | 1 |

## Abhängigkeiten
- Benötigt: [SYS-002, SYS-003]
- Benötigt von: [SYS-004, SYS-005]

## Risiken
| ID | Beschreibung | Schwere | Mitigation |
|----|--------------|---------|------------|
| R1 | Keine Tests | High | Manuelle Regression nötig |
```

### 3.2 API-Dokumentation

```markdown
## Endpoint: GET /api/v1/customers/{id}

### Purpose
Kundendaten abrufen

### Request
| Parameter | Location | Type | Required | Description |
|-----------|----------|------|----------|-------------|
| id | path | string | yes | Customer ID |
| includeOrders | query | boolean | no | Include order history |

### Response (200 OK)
```json
{
  "id": "string",
  "name": "string",
  "status": "active|inactive"
}
```

### Error Responses
| Code | Bedeutung | Wann |
|------|-----------|------|
| 404 | Not Found | Customer existiert nicht |
| 403 | Forbidden | Keine Berechtigung |

### Source Code Location
- Controller: `src/api/CustomerController.java:45`
- Service: `src/service/CustomerService.java:23`
```

### 3.3 Datenfluss-Dokumentation

```mermaid
sequenceDiagram
    participant UI as Frontend
    participant API as Order API
    participant SVC as Order Service
    participant DB as Order DB
    participant MSG as Message Bus
    participant INV as Inventory System

    UI->>API: POST /orders
    API->>SVC: createOrder()
    SVC->>DB: INSERT order
    SVC->>MSG: publish OrderCreated
    MSG->>INV: consume OrderCreated
    SVC-->>API: OrderDTO
    API-->>UI: 201 Created
```

---

## 4. Cross-Cutting Concerns

### 4.1 Sicherheit

Pro System dokumentieren:
- Authentifizierungsmechanismus
- Autorisierungsmodell (RBAC/ABAC)
- Sensitive Daten (PII, Credentials)
- Verschlüsselung (at-rest, in-transit)
- Bekannte Vulnerabilities

### 4.2 Datenmanagement

- Datenklassifizierung (Public/Internal/Confidential)
- Retention Policies
- Backup/Recovery
- GDPR-relevante Daten

### 4.3 Observability

- Logging-Strategie (Strukturiert? Zentralisiert?)
- Metriken (Was wird gemessen?)
- Alerting (Wer wird bei was benachrichtigt?)
- Tracing (Verteilte Traces verfügbar?)

---

## 5. Qualitätskriterien

### 5.1 Dokumentations-Checkliste

- [ ] System-Zweck ist in 1-2 Sätzen erklärbar
- [ ] Alle Schnittstellen sind identifiziert und katalogisiert
- [ ] Datenflüsse zu/von anderen Systemen sind visualisiert
- [ ] Technologie-Stack ist vollständig
- [ ] Build- und Deployment-Prozess ist dokumentiert
- [ ] Kritische Business-Logik ist identifiziert
- [ ] Bekannte Risiken sind erfasst
- [ ] Code-Referenzen zu wichtigen Stellen vorhanden

### 5.2 Einheitlichkeit

**Naming Conventions:**
- System-IDs: `SYS-XXX` (dreistellig, fortlaufend)
- Interface-IDs: `{SYS-ID}-IN-XXX` / `{SYS-ID}-OUT-XXX`
- Dateinamen: `kebab-case.md`
- Verzeichnisse: `numbered-kebab-case/`

**Terminologie:**
- Einheitliches Glossar pflegen
- Abkürzungen beim ersten Vorkommen ausschreiben
- Englische Fachbegriffe konsistent verwenden

---

## 6. Tools & Automatisierung

### 6.1 Empfohlene Tools

| Zweck | Tool | Zweck |
|-------|------|-------|
| Code-Analyse | `cloc`, `scc` | Code-Statistiken |
| Dependency-Scan | `dependency-check` | Sicherheitslücken |
| API-Discovery | `swagger-codegen`, Postman | API-Dokumentation |
| Diagramme | Mermaid, PlantUML | Visualisierungen |
| Static Analysis | SonarQube, CodeQL | Code-Qualität |

### 6.2 Automatisierbare Extraktion

```bash
# Code-Metriken
cloc . --json > metrics.json

# Dependencies
mvn dependency:tree > dependencies.txt
npm list --json > dependencies.json

# API-Endpunkte (Spring)
grep -r "@RequestMapping\|@GetMapping\|@PostMapping" --include="*.java" .

# Datenbank-Schema
pg_dump --schema-only > schema.sql
```

---

## 7. Review-Prozess

### 7.1 Selbst-Review vor Abgabe

- [ ] Struktur entspricht Template
- [ ] Alle Pflichtfelder ausgefüllt
- [ ] Diagramme sind lesbar
- [ ] Code-Referenzen sind korrekt
- [ ] Keine spekulativen Aussagen ohne Markierung

### 7.2 Peer-Review

- Zweiter Analyst prüft:
  - Vollständigkeit der Schnittstellen
  - Plausibilität der Architektur-Darstellung
  - Konsistenz mit anderen System-Dokumentationen

---

## 8. Erweiterung für Landschafts-Übersicht

### 8.1 System-Landscape-Diagramm

```mermaid
graph TB
    subgraph "Customer Channel"
        WEB[Web Portal]
        APP[Mobile App]
    end

    subgraph "Core Systems"
        CRM[CRM System]
        BILL[Billing Engine]
        PROV[Provisioning]
    end

    subgraph "Integration"
        ESB[Enterprise Service Bus]
    end

    WEB --> ESB
    APP --> ESB
    ESB --> CRM
    ESB --> BILL
    ESB --> PROV
```

### 8.2 Integrations-Matrix

| Von / Nach | CRM | Billing | Inventory | Portal |
|------------|-----|---------|-----------|--------|
| CRM | - | sync | - | read |
| Billing | read | - | check | notify |
| Inventory | - | update | - | display |
| Portal | write | read | read | - |

---

## 9. Anpassung & Erweiterung

### 9.1 System-Typen

Verschiedene System-Typen erfordern Schwerpunkte:

| Typ | Fokus |
|-----|-------|
| Frontend-App | UX-Flows, State-Management, API-Usage |
| API-Service | Endpoints, Auth, Rate-Limiting, Schemas |
| Batch-System | Schedule, Input/Output, Fehlerbehandlung |
| Integration-Layer | Transformationen, Routing, Retry-Logik |
| Legacy-Core | Business-Regeln, Datenmodell, Migration-Pfad |

### 9.2 Iterative Verfeinerung

- Phase 1: Alle Systeme mit Basis-Profil erfassen
- Phase 2: Kritische Systeme vertiefen
- Phase 3: Unklare Schnittstellen auflösen
- Phase 4: Konsistenz-Review über alle Dokumentationen

---

## 10. Knowledge Gaps

Explizit ausgewiesene Unbekannte – diese Liste wird iterativ abgearbeitet:

| ID | Thema | System(e) | Impact | Nächster Schritt |
|----|-------|-----------|--------|------------------|
| KG-001 | Datenbank-Schema für Legacy-Core unvollständig | SYS-042, SYS-078 | Hoch | DB-Reverse-Engineering durchführen |
| KG-002 | Externe API-Authentifizierung unklar | SYS-015, SYS-023 | Mittel | Contact Owner-Team, Credentials lokalisieren |
| KG-003 | Batch-Job-Schedule und Dependencies nicht dokumentiert | SYS-056 | Mittel | Cron-Tab + Job-Logs analysieren |
| KG-004 | Message-Queue-Topics/Queues unbekannt | SYS-031, SYS-067 | Hoch | Broker-Admin-Interface scannen |
| KG-005 | Deployment-Pipeline manuell/undokumentiert | SYS-089 | Niedrig | CI/CD-Config-Files extrahieren |

*Neue Gaps werden bei Analyse entdeckt → hier eintragen, nicht "mental note".*

---

## 11. DB Reverse Engineering

Wo keine oder unzureichende DB-Doku vorhanden ist:

### 11.1 Vorgehen

```bash
# Schema extrahieren (PostgreSQL)
pg_dump --schema-only --no-owner --no-privileges > schema.sql

# Oracle
expdp system/password DIRECTORY=data_pump_dir DUMPFILE=schema.dmp SCHEMAS=appuser CONTENT=METADATA_ONLY

# MySQL
mysqldump --no-data --routines --triggers > schema.sql
```

### 11.2 Analyse-Checkliste

- [ ] Tabellen mit Row-Count (Größenordnung verstehen)
- [ ] Primary Keys und Foreign Keys identifizieren
- [ ] Indizes dokumentieren (Performance-relevant?)
- [ ] Constraints (CHECK, UNIQUE, NOT NULL)
- [ ] Views und ihre Abhängigkeiten
- [ ] Stored Procedures / Functions / Triggers
- [ ] Partitioning-Strategie

### 11.3 ER-Diagramm erstellen

Tools: SchemaSpy, DbVisualizer, DataGrip, oder `eralchemy` (Python):

```bash
# ER-Diagramm aus bestehender DB generieren
eralchemy -i postgresql://user:pass@host/db -o erd.pdf
```

### 11.4 Output

Ergebnis in `01-systems/{system-id}/01-architecture/data-model.md`:

```markdown
## Datenmodell (Reverse-Engineered)

**Quelle:** Schema-Dump vom 2026-04-21
**Confidence:** Hoch / Mittel / Niedrig (je nach Alter der DB)

### Core Entities
| Tabelle | Rows (ca.) | Zweck |
|---------|-----------|-------|
| customers | 2.5M | Kundenstamm |
| orders | 45M | Aufträge |

### Beziehungen
```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    ORDERS ||--|| ORDER_ITEMS : contains
```

### Unklare Felder (Knowledge Gaps)
| Tabelle | Feld | Vermutung | To-Do |
|---------|------|-----------|-------|
| orders | legacy_ref | Altsystem-Referenz? | Mit Owner klären |
```

---

## 12. Appendix

### A. Glossar

| Begriff | Definition |
|---------|------------|
| BSS | Business Support System |
| ESB | Enterprise Service Bus |
| PII | Personally Identifiable Information |
| Tight Coupling | Direkte, starke Abhängigkeit zwischen Systemen |

### B. Templates

Siehe `99-templates/` Verzeichnis für:
- `system-profile-template.md`
- `api-spec-template.md`
- `analysis-checklist.md`

### C. Beispiel-System

Vollständiges Beispiel unter `01-systems/example-reference-system/`
