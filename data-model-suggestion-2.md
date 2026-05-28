# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Pharmacy Management System · Created: 2026-05-19

## Philosophy

This model treats every state change in the pharmacy system as an immutable domain event stored in an append-only event store. The current state of any entity (prescription, dispensing, inventory, controlled substance balance) is derived by replaying its event stream. Separate read models (materialized views / projections) are maintained for operational queries — the Command Query Responsibility Segregation (CQRS) pattern.

Pharmacy management is uniquely suited to event sourcing because the domain is already event-driven by regulation: DEA requires chain-of-custody logs for every controlled substance movement, HIPAA mandates complete access audit trails, NCPDP transactions are inherently message-based (NEWRX, CANRX, RXFILL events), and state pharmacy boards may request "what was true at time T" reconstructions during audits. Rather than bolt audit logging onto a mutable relational model, this approach makes the audit trail the source of truth.

Event sourcing has been adopted by 57% of organizations in regulated industries as of 2025-2026. The pharmaceutical industry specifically uses event sourcing in drug supply chain tracking (DSCSA compliance), clinical trial data management, and real-time dispensing analytics. This model is best suited for teams that prioritize regulatory defensibility, temporal queries, and AI analytics over query simplicity.

**Best for:** Organizations where DEA/HIPAA audit defensibility, temporal reconstruction ("what did we know at time X?"), and rich event analytics for AI are the top priorities.

**Trade-offs:**
- (+) Perfect, immutable audit trail — every change to every entity is permanently recorded
- (+) Temporal queries are trivial: reconstruct any entity's state at any point in time
- (+) Natural fit for NCPDP message-based workflows (each SCRIPT message becomes an event)
- (+) Rich event stream feeds AI/ML models for adherence prediction, demand forecasting, and anomaly detection
- (+) Enables event replay for debugging, compliance investigations, and "what-if" analysis
- (-) Higher storage requirements — all events retained forever (regulatory requirement anyway)
- (-) Read model complexity — must build and maintain materialized projections
- (-) Eventual consistency between event store and read models (typically milliseconds, but must be designed for)
- (-) Harder mental model for developers unfamiliar with CQRS; debugging requires understanding projections
- (-) Schema evolution of events requires careful versioning (upcasting)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| NCPDP SCRIPT v2022011/v2023011 | Each SCRIPT message (NEWRX, REFREQ, CANRX, RXFILL) is stored as a domain event; natural 1:1 mapping. |
| NCPDP Telecommunication D.0/F6 | Claim submission and response are separate events; enables temporal analysis of adjudication patterns. |
| DEA 21 CFR 1300-1321 | Controlled substance events form an immutable chain-of-custody log by design — no separate audit table needed. |
| HIPAA Security Rule | Event store IS the audit trail; every PHI access is an event. No data can be modified without a new event. |
| DSCSA | Drug serialization verification events create an immutable provenance chain from manufacturer to patient. |
| HL7 FHIR R4 | Read models (projections) produce FHIR-compliant resource representations for API consumers. |
| ISO 17523:2025 | Prescription lifecycle events capture all data elements required by ISO e-prescription standard. |
| GS1 | Product verification events include GTIN, serial number, and lot — permanent verification record. |

---

## Event Store (Core Infrastructure)

```sql
-- The single source of truth: append-only event store
CREATE TABLE events (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,            -- Aggregate root ID (prescription, patient, inventory item)
    stream_type     VARCHAR(50) NOT NULL,     -- 'prescription', 'patient', 'inventory', 'dispensing', 'claim'
    event_type      VARCHAR(100) NOT NULL,    -- 'PrescriptionReceived', 'DrugDispensed', 'ClaimSubmitted'
    event_version   INTEGER NOT NULL,         -- Sequence number within stream (optimistic concurrency)
    occurred_at     TIMESTAMPTZ NOT NULL,     -- When the event happened in the real world
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),  -- When we stored it
    caused_by       UUID,                     -- User or system that caused this event
    correlation_id  UUID,                     -- Links related events across aggregates
    causation_id    UUID,                     -- The event or command that directly caused this event
    organization_id UUID NOT NULL,            -- Tenant isolation
    location_id     UUID,                     -- Pharmacy location context
    metadata        JSONB NOT NULL DEFAULT '{}',  -- Non-domain metadata (IP, user-agent, source system)
    payload         JSONB NOT NULL,           -- The event data itself
    schema_version  INTEGER NOT NULL DEFAULT 1,  -- For event schema evolution (upcasting)
    UNIQUE(stream_id, event_version)          -- Optimistic concurrency control
);

-- Append-only enforcement (no updates or deletes allowed)
CREATE RULE no_update_events AS ON UPDATE TO events DO INSTEAD NOTHING;
CREATE RULE no_delete_events AS ON DELETE TO events DO INSTEAD NOTHING;

-- Indexes for event store access patterns
CREATE INDEX idx_events_stream ON events(stream_id, event_version);
CREATE INDEX idx_events_type ON events(stream_type, event_type, occurred_at);
CREATE INDEX idx_events_org ON events(organization_id, occurred_at);
CREATE INDEX idx_events_correlation ON events(correlation_id);
CREATE INDEX idx_events_occurred ON events(occurred_at);

-- Partition by month for storage management and archival
-- In production: CREATE TABLE events ... PARTITION BY RANGE (occurred_at);
```

## Event Type Catalog

```sql
-- Registry of all known event types with their JSON schema
CREATE TABLE event_type_registry (
    event_type      VARCHAR(100) PRIMARY KEY,
    stream_type     VARCHAR(50) NOT NULL,
    description     TEXT NOT NULL,
    payload_schema  JSONB NOT NULL,           -- JSON Schema for validation
    schema_version  INTEGER NOT NULL DEFAULT 1,
    is_deprecated   BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Example event types:
-- Prescription lifecycle
-- 'PrescriptionReceived', 'PrescriptionVerified', 'PrescriptionOnHold',
-- 'PrescriptionCancelled', 'PrescriptionTransferred', 'PrescriptionExpired'
-- Dispensing lifecycle
-- 'DispensingStarted', 'DURAlertGenerated', 'DURAlertOverridden',
-- 'DrugDispensed', 'PharmacistVerified', 'ReadyForPickup',
-- 'MedicationPickedUp', 'MedicationDelivered', 'DispensingReversed'
-- Claims lifecycle
-- 'ClaimSubmitted', 'ClaimPaid', 'ClaimRejected', 'ClaimReversed', 'ClaimRebilled'
-- Controlled substance
-- 'CSReceived', 'CSDispensed', 'CSDestroyed', 'CSCounted', 'CSDiscrepancyFound'
-- Inventory
-- 'InventoryReceived', 'InventoryDispensed', 'InventoryAdjusted',
-- 'InventoryTransferred', 'ReorderTriggered', 'ShortageAlertReceived'
-- Patient
-- 'PatientRegistered', 'PatientUpdated', 'AllergyAdded', 'AllergyRemoved',
-- 'InsuranceAdded', 'InsuranceUpdated'
```

## Event Payload Examples

```sql
-- Example: PrescriptionReceived event payload
-- {
--   "rx_number": "RX-2026-001234",
--   "patient_id": "uuid-...",
--   "prescriber_id": "uuid-...",
--   "prescriber_npi": "1234567890",
--   "drug": {
--     "rxcui": "197361",
--     "name": "Lisinopril 10 MG Oral Tablet",
--     "ndc": "00093071001"
--   },
--   "quantity": 30,
--   "days_supply": 30,
--   "refills_authorized": 5,
--   "sig_text": "Take 1 tablet by mouth once daily",
--   "daw_code": "0",
--   "origin": "e_prescribe",
--   "script_message_id": "MSG-20260519-XYZ",
--   "is_controlled": false,
--   "written_date": "2026-05-19"
-- }

-- Example: DrugDispensed event payload
-- {
--   "prescription_id": "uuid-...",
--   "fill_number": 0,
--   "ndc_dispensed": "00093071001",
--   "quantity_dispensed": 30,
--   "days_supply": 30,
--   "pharmacist_id": "uuid-...",
--   "generic_substituted": false,
--   "pricing": {
--     "acquisition_cost": 2.50,
--     "dispensing_fee": 10.00,
--     "usual_customary": 15.00,
--     "patient_copay": 5.00
--   }
-- }

-- Example: CSDispensed event payload (controlled substance)
-- {
--   "prescription_id": "uuid-...",
--   "dea_schedule": "II",
--   "drug_ndc": "00406052301",
--   "drug_name": "Oxycodone HCl 5 MG Tablet",
--   "quantity": 60,
--   "balance_after": 240,
--   "dispensed_by": "uuid-...",
--   "witnessed_by": "uuid-...",
--   "patient_id": "uuid-...",
--   "pdmp_data": {
--     "state": "NY",
--     "reported": true,
--     "report_timestamp": "2026-05-19T14:30:00Z"
--   }
-- }
```

## Command Handlers (Write Side)

```sql
-- Commands table (optional — for command auditing and retry)
CREATE TABLE commands (
    command_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    command_type    VARCHAR(100) NOT NULL,     -- 'ReceivePrescription', 'DispenseMedication', 'SubmitClaim'
    payload         JSONB NOT NULL,
    issued_by       UUID NOT NULL,
    issued_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    organization_id UUID NOT NULL,
    location_id     UUID,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'processed', 'rejected', 'failed')),
    error_message   TEXT,
    resulting_events UUID[],                   -- Array of event_ids produced by this command
    processed_at    TIMESTAMPTZ
);

CREATE INDEX idx_commands_status ON commands(status) WHERE status = 'pending';
CREATE INDEX idx_commands_type ON commands(command_type, issued_at);
```

## Read Models (Projections)

```sql
-- ============================================================
-- PROJECTION: Current prescription state (rebuilt from events)
-- ============================================================
CREATE TABLE rx_prescription_view (
    id              UUID PRIMARY KEY,          -- Same as stream_id
    organization_id UUID NOT NULL,
    location_id     UUID NOT NULL,
    rx_number       VARCHAR(20) NOT NULL,
    patient_id      UUID NOT NULL,
    prescriber_id   UUID NOT NULL,
    drug_rxcui      VARCHAR(20),
    drug_name       VARCHAR(500),
    drug_ndc        VARCHAR(11),
    quantity_prescribed DECIMAL(10,2),
    days_supply     INTEGER,
    refills_authorized INTEGER,
    refills_remaining INTEGER,
    sig_text        TEXT,
    daw_code        VARCHAR(2),
    origin          VARCHAR(30),
    status          VARCHAR(30) NOT NULL,
    is_controlled   BOOLEAN DEFAULT FALSE,
    dea_schedule    VARCHAR(5),
    written_date    DATE,
    expiration_date DATE,
    received_at     TIMESTAMPTZ,
    last_filled_at  TIMESTAMPTZ,
    last_event_version INTEGER NOT NULL,       -- For idempotent projection updates
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_rx_view_patient ON rx_prescription_view(patient_id);
CREATE INDEX idx_rx_view_status ON rx_prescription_view(status) WHERE status NOT IN ('dispensed', 'cancelled', 'expired');
CREATE INDEX idx_rx_view_rx_number ON rx_prescription_view(organization_id, rx_number);

-- ============================================================
-- PROJECTION: Current dispensing queue (active workflow items)
-- ============================================================
CREATE TABLE rx_dispensing_queue_view (
    id              UUID PRIMARY KEY,
    prescription_id UUID NOT NULL,
    location_id     UUID NOT NULL,
    fill_number     INTEGER NOT NULL,
    patient_name    VARCHAR(200),
    drug_name       VARCHAR(500),
    ndc_dispensed   VARCHAR(11),
    quantity        DECIMAL(10,2),
    status          VARCHAR(30) NOT NULL,
    priority        INTEGER DEFAULT 0,        -- Higher = more urgent
    assigned_to     UUID,
    entered_at      TIMESTAMPTZ,
    ready_at        TIMESTAMPTZ,
    last_event_version INTEGER NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_queue_location_status ON rx_dispensing_queue_view(location_id, status, priority DESC);

-- ============================================================
-- PROJECTION: Patient medication profile (current active meds)
-- ============================================================
CREATE TABLE rx_patient_med_profile_view (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id      UUID NOT NULL,
    prescription_id UUID NOT NULL,
    drug_rxcui      VARCHAR(20),
    drug_name       VARCHAR(500),
    strength        VARCHAR(100),
    sig_text        TEXT,
    prescriber_name VARCHAR(200),
    last_fill_date  DATE,
    next_fill_date  DATE,
    refills_remaining INTEGER,
    is_active       BOOLEAN DEFAULT TRUE,
    adherence_score DECIMAL(5,4),             -- Computed from fill patterns
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_med_profile_patient ON rx_patient_med_profile_view(patient_id) WHERE is_active = TRUE;

-- ============================================================
-- PROJECTION: Controlled substance perpetual inventory
-- ============================================================
CREATE TABLE rx_cs_inventory_view (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    location_id     UUID NOT NULL,
    drug_ndc        VARCHAR(11) NOT NULL,
    dea_schedule    VARCHAR(5) NOT NULL,
    drug_name       VARCHAR(500),
    current_balance DECIMAL(10,2) NOT NULL,
    last_count_date DATE,
    last_count_balance DECIMAL(10,2),
    discrepancy_flag BOOLEAN DEFAULT FALSE,
    last_event_id   UUID,
    last_event_version INTEGER NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(location_id, drug_ndc)
);

CREATE INDEX idx_cs_inv_location ON rx_cs_inventory_view(location_id);
CREATE INDEX idx_cs_inv_discrepancy ON rx_cs_inventory_view(discrepancy_flag) WHERE discrepancy_flag = TRUE;

-- ============================================================
-- PROJECTION: Claims processing status
-- ============================================================
CREATE TABLE rx_claims_view (
    id              UUID PRIMARY KEY,
    dispensing_id   UUID NOT NULL,
    prescription_id UUID NOT NULL,
    patient_id      UUID NOT NULL,
    insurance_bin   VARCHAR(10),
    ndc             VARCHAR(11),
    status          VARCHAR(20) NOT NULL,
    total_paid      DECIMAL(10,2),
    patient_pay     DECIMAL(10,2),
    reject_codes    VARCHAR(100)[],
    submitted_at    TIMESTAMPTZ,
    responded_at    TIMESTAMPTZ,
    last_event_version INTEGER NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_claims_view_status ON rx_claims_view(status) WHERE status IN ('pending', 'rejected');

-- ============================================================
-- PROJECTION: Inventory levels (general, non-controlled)
-- ============================================================
CREATE TABLE rx_inventory_view (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    location_id     UUID NOT NULL,
    drug_package_id UUID NOT NULL,
    ndc             VARCHAR(11) NOT NULL,
    drug_name       VARCHAR(500),
    quantity_on_hand DECIMAL(10,2) NOT NULL,
    reorder_point   DECIMAL(10,2),
    par_level       DECIMAL(10,2),
    below_reorder   BOOLEAN DEFAULT FALSE,
    last_dispensed_at TIMESTAMPTZ,
    last_received_at TIMESTAMPTZ,
    last_event_version INTEGER NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(location_id, ndc)
);

CREATE INDEX idx_inv_view_reorder ON rx_inventory_view(location_id) WHERE below_reorder = TRUE;
```

## Snapshot Store (Performance Optimization)

```sql
-- Snapshots avoid replaying long event streams for frequently-accessed aggregates
CREATE TABLE snapshots (
    stream_id       UUID NOT NULL,
    stream_type     VARCHAR(50) NOT NULL,
    event_version   INTEGER NOT NULL,         -- Version at which snapshot was taken
    state           JSONB NOT NULL,           -- Serialized aggregate state
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (stream_id, event_version)
);

-- Keep only the most recent snapshot per stream (cleanup job)
CREATE INDEX idx_snapshots_stream ON snapshots(stream_id, event_version DESC);
```

## Projection Checkpoints

```sql
-- Tracks where each projection has processed up to (for restart/recovery)
CREATE TABLE projection_checkpoints (
    projection_name VARCHAR(100) PRIMARY KEY,
    last_event_id   UUID NOT NULL,
    last_event_at   TIMESTAMPTZ NOT NULL,
    events_processed BIGINT NOT NULL DEFAULT 0,
    last_updated    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## Reference Data (Static/Slowly-Changing)

```sql
-- These tables are NOT event-sourced — they are reference data
CREATE TABLE ref_organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    org_type        VARCHAR(50) NOT NULL,
    dea_number      VARCHAR(20),
    npi             VARCHAR(10),
    ncpdp_id        VARCHAR(10),
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE ref_pharmacy_locations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES ref_organizations(id),
    name            VARCHAR(255) NOT NULL,
    ncpdp_id        VARCHAR(10),
    npi             VARCHAR(10),
    dea_number      VARCHAR(20),
    state_code      CHAR(2),
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE ref_drugs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rxcui           VARCHAR(20),
    name            VARCHAR(500) NOT NULL,
    brand_name      VARCHAR(500),
    ndc             VARCHAR(11),
    gtin            VARCHAR(14),
    dea_schedule    VARCHAR(5),
    strength        VARCHAR(100),
    dose_form       VARCHAR(100),
    route           VARCHAR(50),
    manufacturer    VARCHAR(255),
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE ref_prescribers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    npi             VARCHAR(10) NOT NULL,
    dea_number      VARCHAR(20),
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    suffix          VARCHAR(20),
    specialty       VARCHAR(100),
    is_active       BOOLEAN DEFAULT TRUE,
    last_verified_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE ref_users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES ref_organizations(id),
    email           VARCHAR(255) NOT NULL,
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    user_type       VARCHAR(30) NOT NULL,
    is_active       BOOLEAN DEFAULT TRUE,
    mfa_enabled     BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_ref_drugs_rxcui ON ref_drugs(rxcui);
CREATE INDEX idx_ref_drugs_ndc ON ref_drugs(ndc);
CREATE INDEX idx_ref_prescribers_npi ON ref_prescribers(npi);
```

## Example Queries

### Reconstruct prescription state at a specific point in time

```sql
-- "What was the state of prescription X at 2:00 PM on May 15?"
SELECT payload
FROM events
WHERE stream_id = 'prescription-uuid-here'
  AND stream_type = 'prescription'
  AND occurred_at <= '2026-05-15 14:00:00-04'
ORDER BY event_version ASC;
-- Application code replays these events to rebuild the state
```

### Controlled substance audit trail for DEA inspection

```sql
-- Complete chain of custody for a specific drug at a location
SELECT
    e.event_type,
    e.occurred_at,
    e.payload->>'quantity' AS quantity,
    e.payload->>'balance_after' AS balance_after,
    e.payload->>'dispensed_by' AS performed_by,
    e.payload->>'witnessed_by' AS witnessed_by,
    e.payload->'pdmp_data'->>'reported' AS pdmp_reported
FROM events e
WHERE e.stream_type = 'controlled_substance'
  AND e.location_id = 'location-uuid'
  AND e.payload->>'drug_ndc' = '00406052301'
  AND e.occurred_at BETWEEN '2026-01-01' AND '2026-05-19'
ORDER BY e.occurred_at;
```

### HIPAA access report (all PHI access for a patient)

```sql
-- Every event that touched patient data in the last 30 days
SELECT
    e.event_type,
    e.occurred_at,
    e.caused_by,
    e.metadata->>'ip_address' AS ip_address,
    e.metadata->>'action' AS action
FROM events e
WHERE e.payload->>'patient_id' = 'patient-uuid-here'
  AND e.occurred_at >= NOW() - INTERVAL '30 days'
ORDER BY e.occurred_at;
```

### Feed AI model with dispensing event stream

```sql
-- All dispensing events for adherence prediction model training
SELECT
    e.payload->>'patient_id' AS patient_id,
    e.payload->>'drug_rxcui' AS drug_rxcui,
    e.occurred_at AS dispensed_at,
    (e.payload->>'days_supply')::int AS days_supply,
    (e.payload->>'quantity_dispensed')::decimal AS quantity
FROM events e
WHERE e.event_type = 'DrugDispensed'
  AND e.organization_id = 'org-uuid'
  AND e.occurred_at >= NOW() - INTERVAL '2 years'
ORDER BY e.payload->>'patient_id', e.occurred_at;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 1 | events (append-only, partitioned by month) |
| Event Infrastructure | 3 | event_type_registry, commands, projection_checkpoints |
| Snapshots | 1 | snapshots (performance optimization) |
| Read Models (Projections) | 6 | prescription_view, dispensing_queue, patient_med_profile, cs_inventory, claims, inventory |
| Reference Data | 5 | organizations, locations, drugs, prescribers, users |
| **Total** | **16** | Fewer tables; complexity is in event payloads and projections |

---

## Key Design Decisions

1. **Single `events` table as the source of truth** — all domain state changes are immutable events. This naturally satisfies DEA chain-of-custody, HIPAA access logging, and DSCSA verification trail requirements without any additional audit infrastructure.

2. **JSONB payloads with schema versioning** — event payloads are JSON for flexibility. The `schema_version` field enables forward-compatible event evolution: new projections can handle both v1 and v2 payloads via upcasting functions.

3. **Append-only enforcement via PostgreSQL rules** — `NO UPDATE` and `NO DELETE` rules make the event store physically immutable, satisfying regulatory requirements that audit trails cannot be tampered with.

4. **Correlation and causation IDs** — these fields enable tracing the full lifecycle of a prescription from e-prescribe receipt through dispensing to claim payment, even across aggregate boundaries. Critical for investigating claim rejections or DUR alert patterns.

5. **Read models are disposable** — projections can be dropped and rebuilt from the event store at any time. This means schema changes to read models are free of data migration risk — just rebuild the projection.

6. **Snapshots for performance** — long-lived aggregates (patients with years of history) use periodic snapshots to avoid replaying thousands of events. Snapshots are taken every N events (configurable per stream type).

7. **Reference data is NOT event-sourced** — drug master data, prescriber registries, and organizational data change slowly and don't benefit from event sourcing. They use conventional mutable tables.

8. **Optimistic concurrency via `(stream_id, event_version)` unique constraint** — prevents conflicting concurrent writes to the same aggregate (e.g., two pharmacists trying to verify the same prescription simultaneously).

9. **Projection checkpoints enable exactly-once processing** — each projection tracks its last processed event, enabling restart after failures without duplicate processing or data loss.

10. **Natural NCPDP SCRIPT alignment** — NCPDP SCRIPT is already a message-based protocol (NEWRX, REFREQ, RXFILL, CANRX). Each message type maps directly to a domain event type, making e-prescribe integration a matter of translating SCRIPT XML to event payloads.
