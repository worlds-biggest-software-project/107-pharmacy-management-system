# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Pharmacy Management System · Created: 2026-05-19

## Philosophy

This model follows traditional third-normal-form (3NF) relational design with a separate table for every distinct concept. Every entity — patient, prescriber, medication, prescription, dispensing record, claim, inventory item — has its own table with strict foreign key relationships. Reference data (drug master, NDC codes, RxNorm mappings, DEA schedules, insurance plans) lives in dedicated lookup tables that enforce data integrity at the database level.

This approach mirrors how NCPDP SCRIPT segments map to discrete data elements (PVD for providers, PTT for patients, DRU for drugs) and aligns naturally with HL7 FHIR resource boundaries (MedicationRequest, MedicationDispense, Patient, Practitioner, Organization). The schema is designed so that every FHIR resource and every NCPDP transaction segment has a clear home table, making standards compliance verifiable by structure rather than convention.

Normalized relational models are the dominant pattern in production pharmacy systems today. McKesson EnterpriseRx, PioneerRx, and QS/1 all use relational backends. This approach is best suited when data integrity, regulatory auditability, and complex cross-entity reporting are paramount — all of which apply to pharmacy management.

**Best for:** Teams building a compliance-first platform where data integrity, regulatory audit readiness, and standards alignment are the top priorities.

**Trade-offs:**
- (+) Maximum data integrity via foreign keys, unique constraints, and check constraints
- (+) Natural alignment with NCPDP segments and FHIR resources — each standard maps to tables
- (+) Complex cross-entity queries (e.g., "all controlled substance dispensings for patient X across locations in date range") are straightforward JOINs
- (+) Well-understood by most developers and DBAs; extensive tooling support
- (-) High table count (~55-65 tables) increases migration complexity
- (-) Schema changes require DDL migrations; adding jurisdiction-specific fields means ALTER TABLE
- (-) Many-table JOINs for common workflows (prescription + patient + drug + prescriber + insurance) can require query optimization
- (-) Audit trail requires separate audit tables or triggers, adding write overhead

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| NCPDP SCRIPT v2022011/v2023011 | Prescription table fields map to NEWRX segments (PVD, PTT, DRU, SIG). Transaction types stored as enum. |
| NCPDP Telecommunication D.0/F6 | Claims table segments map to D.0 fields: NDC (407-D7), DAW code (408-D8), quantity (442-E7), days supply (405-D5). |
| HL7 FHIR R4 MedicationRequest | `prescriptions` table maps to MedicationRequest resource; status codes use FHIR ValueSet. |
| HL7 FHIR R4 MedicationDispense | `dispensings` table maps to MedicationDispense; includes whenPrepared, whenHandedOver. |
| RxNorm | `drugs` table includes `rxcui` column; `drug_rxnorm_mappings` table for multi-level concept linking. |
| NDC (FDA) | `drug_packages` table keyed by 11-digit NDC; links to GS1 GTIN for DSCSA compliance. |
| ISO 17523:2025 | Prescription data elements align with ISO e-prescription information object requirements. |
| ISO 11616:2017 (IDMP) | Drug identification at ingredient, product, and package levels reflected in `drug_ingredients`, `drugs`, `drug_packages`. |
| DEA 21 CFR 1300-1321 | `controlled_substance_log` with chain-of-custody fields; `dea_schedules` reference table. |
| HIPAA Security Rule | `audit_log` table captures all PHI access; `user_sessions` tracks authentication events. |
| GS1/DSCSA | `drug_packages.gtin`, `drug_serialization` table for track-and-trace at package level. |

---

## Core Identity & Multi-Tenancy

```sql
-- Tenant isolation for multi-pharmacy deployment
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    org_type        VARCHAR(50) NOT NULL CHECK (org_type IN ('independent', 'chain', 'hospital', 'ltc', 'specialty')),
    dea_number      VARCHAR(20),
    npi             VARCHAR(10),          -- NPI per NPPES
    ncpdp_id        VARCHAR(10),          -- NCPDP Provider ID
    nabp_number     VARCHAR(10),          -- NABP e-Profile ID
    address_line1   VARCHAR(255),
    address_line2   VARCHAR(255),
    city            VARCHAR(100),
    state_code      CHAR(2),              -- ISO 3166-2:US
    zip_code        VARCHAR(10),
    phone           VARCHAR(20),
    fax             VARCHAR(20),
    timezone        VARCHAR(50) DEFAULT 'America/New_York',
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE pharmacy_locations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    ncpdp_id        VARCHAR(10) UNIQUE,
    npi             VARCHAR(10),
    dea_number      VARCHAR(20),
    nabp_number     VARCHAR(10),
    address_line1   VARCHAR(255),
    address_line2   VARCHAR(255),
    city            VARCHAR(100),
    state_code      CHAR(2),
    zip_code        VARCHAR(10),
    phone           VARCHAR(20),
    fax             VARCHAR(20),
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_pharmacy_locations_org ON pharmacy_locations(organization_id);
CREATE INDEX idx_pharmacy_locations_ncpdp ON pharmacy_locations(ncpdp_id);
```

## Users & Access Control

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    email           VARCHAR(255) NOT NULL,
    password_hash   VARCHAR(255) NOT NULL,
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    npi             VARCHAR(10),
    dea_number      VARCHAR(20),
    state_license   VARCHAR(50),
    user_type       VARCHAR(30) NOT NULL CHECK (user_type IN ('pharmacist', 'pharmacy_tech', 'admin', 'manager', 'clerk')),
    is_active       BOOLEAN DEFAULT TRUE,
    mfa_enabled     BOOLEAN DEFAULT FALSE,  -- NIST SP 800-63B AAL2 for EPCS
    mfa_secret      VARCHAR(255),
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(organization_id, email)
);

CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(100) NOT NULL,
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE permissions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            VARCHAR(100) UNIQUE NOT NULL,  -- e.g. 'rx.dispense', 'cs.access', 'inventory.adjust'
    description     TEXT,
    category        VARCHAR(50) NOT NULL
);

CREATE TABLE role_permissions (
    role_id         UUID NOT NULL REFERENCES roles(id),
    permission_id   UUID NOT NULL REFERENCES permissions(id),
    PRIMARY KEY (role_id, permission_id)
);

CREATE TABLE user_roles (
    user_id         UUID NOT NULL REFERENCES users(id),
    role_id         UUID NOT NULL REFERENCES roles(id),
    location_id     UUID REFERENCES pharmacy_locations(id),  -- NULL = all locations
    PRIMARY KEY (user_id, role_id, location_id)
);

CREATE TABLE user_locations (
    user_id         UUID NOT NULL REFERENCES users(id),
    location_id     UUID NOT NULL REFERENCES pharmacy_locations(id),
    is_primary      BOOLEAN DEFAULT FALSE,
    PRIMARY KEY (user_id, location_id)
);

CREATE INDEX idx_users_org ON users(organization_id);
```

## Patient Management

```sql
CREATE TABLE patients (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    mrn             VARCHAR(50),           -- Medical Record Number (org-specific)
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    middle_name     VARCHAR(100),
    date_of_birth   DATE NOT NULL,
    gender          VARCHAR(20),
    ssn_last_four   CHAR(4),               -- Encrypted at rest; for identity verification
    address_line1   VARCHAR(255),
    address_line2   VARCHAR(255),
    city            VARCHAR(100),
    state_code      CHAR(2),
    zip_code        VARCHAR(10),
    phone_primary   VARCHAR(20),
    phone_secondary VARCHAR(20),
    email           VARCHAR(255),
    preferred_language VARCHAR(10) DEFAULT 'en',
    allergies_reviewed_at TIMESTAMPTZ,
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE patient_allergies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id      UUID NOT NULL REFERENCES patients(id),
    allergen_type   VARCHAR(30) NOT NULL CHECK (allergen_type IN ('drug', 'drug_class', 'food', 'environmental')),
    allergen_name   VARCHAR(255) NOT NULL,
    rxcui           VARCHAR(20),           -- RxNorm CUI if drug allergy
    reaction        VARCHAR(255),
    severity        VARCHAR(20) CHECK (severity IN ('mild', 'moderate', 'severe', 'life_threatening')),
    onset_date      DATE,
    reported_by     VARCHAR(100),
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE patient_insurance (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id      UUID NOT NULL REFERENCES patients(id),
    plan_name       VARCHAR(255),
    bin_number      VARCHAR(10),           -- NCPDP BIN (101-A1)
    pcn             VARCHAR(20),           -- Processor Control Number (104-A4)
    group_number    VARCHAR(20),           -- Group ID (301-C1)
    member_id       VARCHAR(50),           -- Cardholder ID (302-C2)
    person_code     VARCHAR(5),            -- Person Code (303-C3)
    relationship    VARCHAR(20),
    pbm_name        VARCHAR(255),
    effective_date  DATE,
    termination_date DATE,
    is_primary      BOOLEAN DEFAULT TRUE,
    card_image_url  VARCHAR(500),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_patients_org_name ON patients(organization_id, last_name, first_name);
CREATE INDEX idx_patients_dob ON patients(date_of_birth);
CREATE INDEX idx_patient_insurance_patient ON patient_insurance(patient_id);
CREATE INDEX idx_patient_allergies_patient ON patient_allergies(patient_id);
```

## Drug Master Data

```sql
-- DEA schedule reference
CREATE TABLE dea_schedules (
    code            VARCHAR(5) PRIMARY KEY,  -- 'II', 'III', 'IV', 'V', 'NA'
    description     VARCHAR(100) NOT NULL,
    requires_epcs   BOOLEAN DEFAULT FALSE,
    max_refills     INTEGER                  -- NULL = no limit; Schedule II = 0
);

-- Drug at the clinical concept level (maps to RxNorm)
CREATE TABLE drugs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rxcui           VARCHAR(20),             -- RxNorm Concept Unique Identifier
    name            VARCHAR(500) NOT NULL,   -- Generic name
    brand_name      VARCHAR(500),
    strength        VARCHAR(100),
    dose_form       VARCHAR(100),            -- tablet, capsule, solution, etc.
    route           VARCHAR(50),             -- oral, topical, injectable, etc.
    dea_schedule    VARCHAR(5) REFERENCES dea_schedules(code),
    therapeutic_class VARCHAR(100),
    is_compounded   BOOLEAN DEFAULT FALSE,
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Drug package level (NDC-keyed, maps to FHIR Medication)
CREATE TABLE drug_packages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    drug_id         UUID NOT NULL REFERENCES drugs(id),
    ndc             VARCHAR(11) NOT NULL,    -- 11-digit NDC (5-4-2 format, no dashes)
    gtin            VARCHAR(14),             -- GS1 GTIN for DSCSA track-and-trace
    package_size    DECIMAL(10,2),
    package_unit    VARCHAR(20),             -- EA, ML, GM
    manufacturer    VARCHAR(255),
    labeler_name    VARCHAR(255),
    awp_unit_price  DECIMAL(10,4),           -- Average Wholesale Price per unit
    wac_unit_price  DECIMAL(10,4),           -- Wholesale Acquisition Cost per unit
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Drug ingredients for interaction checking (ISO 11616 IDMP alignment)
CREATE TABLE drug_ingredients (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    drug_id         UUID NOT NULL REFERENCES drugs(id),
    ingredient_name VARCHAR(255) NOT NULL,
    rxcui           VARCHAR(20),
    strength_value  DECIMAL(10,4),
    strength_unit   VARCHAR(20),
    is_active_moiety BOOLEAN DEFAULT TRUE
);

-- DSCSA serialization tracking
CREATE TABLE drug_serialization (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    drug_package_id UUID NOT NULL REFERENCES drug_packages(id),
    serial_number   VARCHAR(50) NOT NULL,
    lot_number      VARCHAR(50) NOT NULL,
    expiration_date DATE NOT NULL,
    gtin            VARCHAR(14) NOT NULL,
    received_at     TIMESTAMPTZ,
    verified        BOOLEAN DEFAULT FALSE,
    verification_response TEXT,
    location_id     UUID REFERENCES pharmacy_locations(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_drugs_rxcui ON drugs(rxcui);
CREATE INDEX idx_drug_packages_ndc ON drug_packages(ndc);
CREATE INDEX idx_drug_packages_gtin ON drug_packages(gtin);
CREATE INDEX idx_drug_packages_drug ON drug_packages(drug_id);
CREATE INDEX idx_drug_serialization_serial ON drug_serialization(serial_number);
CREATE INDEX idx_drug_serialization_lot ON drug_serialization(lot_number);
```

## Drug Interactions

```sql
CREATE TABLE drug_interactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    drug_a_rxcui    VARCHAR(20) NOT NULL,
    drug_b_rxcui    VARCHAR(20) NOT NULL,
    severity        VARCHAR(20) NOT NULL CHECK (severity IN ('minor', 'moderate', 'major', 'contraindicated')),
    description     TEXT NOT NULL,
    clinical_effect TEXT,
    management      TEXT,
    source          VARCHAR(50) NOT NULL,   -- 'drugbank', 'fdb', 'micromedex', 'ai_predicted'
    evidence_level  VARCHAR(20),            -- 'established', 'probable', 'suspected', 'possible'
    last_reviewed   DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(drug_a_rxcui, drug_b_rxcui, source)
);

CREATE INDEX idx_drug_interactions_a ON drug_interactions(drug_a_rxcui);
CREATE INDEX idx_drug_interactions_b ON drug_interactions(drug_b_rxcui);
```

## Prescriber Management

```sql
CREATE TABLE prescribers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    npi             VARCHAR(10) NOT NULL,    -- National Provider Identifier (NPPES)
    dea_number      VARCHAR(20),
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    suffix          VARCHAR(20),             -- MD, DO, NP, PA
    specialty       VARCHAR(100),
    phone           VARCHAR(20),
    fax             VARCHAR(20),
    address_line1   VARCHAR(255),
    city            VARCHAR(100),
    state_code      CHAR(2),
    zip_code        VARCHAR(10),
    spi             VARCHAR(20),             -- Surescripts Provider ID
    is_active       BOOLEAN DEFAULT TRUE,
    last_verified_at TIMESTAMPTZ,            -- Last NPPES verification
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_prescribers_npi ON prescribers(npi);
CREATE INDEX idx_prescribers_dea ON prescribers(dea_number);
CREATE INDEX idx_prescribers_name ON prescribers(last_name, first_name);
```

## Prescription & Dispensing Workflow

```sql
-- Prescription (maps to FHIR MedicationRequest / NCPDP SCRIPT NEWRX)
CREATE TABLE prescriptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    location_id     UUID NOT NULL REFERENCES pharmacy_locations(id),
    rx_number       VARCHAR(20) NOT NULL,    -- Pharmacy-assigned Rx number
    patient_id      UUID NOT NULL REFERENCES patients(id),
    prescriber_id   UUID NOT NULL REFERENCES prescribers(id),
    drug_id         UUID NOT NULL REFERENCES drugs(id),
    drug_package_id UUID REFERENCES drug_packages(id),
    -- Prescription details
    quantity_prescribed DECIMAL(10,2) NOT NULL,
    quantity_unit   VARCHAR(20) NOT NULL,
    days_supply     INTEGER NOT NULL,
    refills_authorized INTEGER NOT NULL DEFAULT 0,
    refills_remaining INTEGER NOT NULL DEFAULT 0,
    sig_text        TEXT NOT NULL,            -- Free-text directions
    sig_code        VARCHAR(50),             -- Structured SIG code (NCPDP SCRIPT 2023)
    daw_code        VARCHAR(2) NOT NULL DEFAULT '0',  -- Dispense As Written (NCPDP 408-D8)
    -- Origin and status
    origin          VARCHAR(30) NOT NULL CHECK (origin IN ('e_prescribe', 'fax', 'phone', 'transfer_in', 'walk_in', 'hardcopy')),
    script_message_id VARCHAR(100),          -- NCPDP SCRIPT message ID
    status          VARCHAR(30) NOT NULL DEFAULT 'received' CHECK (status IN (
        'received', 'in_process', 'on_hold', 'verified', 'ready', 'dispensed',
        'partially_filled', 'cancelled', 'expired', 'transferred_out'
    )),
    -- Controlled substance fields
    is_controlled   BOOLEAN DEFAULT FALSE,
    dea_schedule    VARCHAR(5),
    epcs_verified   BOOLEAN DEFAULT FALSE,   -- EPCS two-factor verified (21 CFR 1311)
    -- Dates
    written_date    DATE NOT NULL,
    expiration_date DATE,                    -- Typically 1 year from written_date
    received_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_filled_at  TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Dispensing record (maps to FHIR MedicationDispense)
CREATE TABLE dispensings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    prescription_id UUID NOT NULL REFERENCES prescriptions(id),
    location_id     UUID NOT NULL REFERENCES pharmacy_locations(id),
    fill_number     INTEGER NOT NULL DEFAULT 0,  -- 0 = original fill
    -- Drug dispensed (may differ from prescribed if generic substitution)
    drug_package_id UUID NOT NULL REFERENCES drug_packages(id),
    ndc_dispensed   VARCHAR(11) NOT NULL,
    quantity_dispensed DECIMAL(10,2) NOT NULL,
    days_supply     INTEGER NOT NULL,
    -- Workflow tracking
    entered_by      UUID REFERENCES users(id),
    verified_by     UUID REFERENCES users(id),   -- Pharmacist who verified
    dispensed_by    UUID REFERENCES users(id),
    counseled_by    UUID REFERENCES users(id),
    status          VARCHAR(30) NOT NULL DEFAULT 'pending' CHECK (status IN (
        'pending', 'data_entry', 'dur_review', 'pharmacist_review',
        'ready_to_fill', 'filling', 'verification', 'ready_for_pickup',
        'picked_up', 'delivered', 'returned', 'reversed'
    )),
    -- Pricing
    usual_and_customary DECIMAL(10,2),
    acquisition_cost DECIMAL(10,2),
    dispensing_fee   DECIMAL(10,2),
    patient_copay    DECIMAL(10,2),
    -- Timestamps
    when_prepared    TIMESTAMPTZ,             -- FHIR MedicationDispense.whenPrepared
    when_handed_over TIMESTAMPTZ,             -- FHIR MedicationDispense.whenHandedOver
    counseling_completed BOOLEAN DEFAULT FALSE,
    patient_signature_url VARCHAR(500),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Drug Utilisation Review alerts
CREATE TABLE dur_alerts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dispensing_id   UUID NOT NULL REFERENCES dispensings(id),
    alert_type      VARCHAR(50) NOT NULL CHECK (alert_type IN (
        'drug_drug', 'drug_allergy', 'dose_range', 'therapeutic_duplication',
        'pregnancy', 'renal_dosing', 'age_specific', 'ai_predicted'
    )),
    severity        VARCHAR(20) NOT NULL,
    description     TEXT NOT NULL,
    drug_a_rxcui    VARCHAR(20),
    drug_b_rxcui    VARCHAR(20),
    source          VARCHAR(50),             -- 'drugbank', 'fdb', 'ai_model_v2'
    ai_confidence   DECIMAL(5,4),            -- AI prediction confidence (0-1)
    outcome         VARCHAR(30) CHECK (outcome IN ('overridden', 'accepted', 'pending', 'auto_resolved')),
    overridden_by   UUID REFERENCES users(id),
    override_reason TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_prescriptions_patient ON prescriptions(patient_id);
CREATE INDEX idx_prescriptions_location ON prescriptions(location_id);
CREATE INDEX idx_prescriptions_rx_number ON prescriptions(organization_id, rx_number);
CREATE INDEX idx_prescriptions_status ON prescriptions(status) WHERE status NOT IN ('dispensed', 'cancelled', 'expired');
CREATE INDEX idx_dispensings_prescription ON dispensings(prescription_id);
CREATE INDEX idx_dispensings_status ON dispensings(status) WHERE status NOT IN ('picked_up', 'reversed');
CREATE INDEX idx_dispensings_location_date ON dispensings(location_id, created_at);
CREATE INDEX idx_dur_alerts_dispensing ON dur_alerts(dispensing_id);
```

## Insurance Claims (NCPDP Telecommunication D.0/F6)

```sql
CREATE TABLE claims (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dispensing_id   UUID NOT NULL REFERENCES dispensings(id),
    insurance_id    UUID NOT NULL REFERENCES patient_insurance(id),
    -- NCPDP D.0 header fields
    transaction_code VARCHAR(5) NOT NULL,     -- B1=billing, B2=reversal, B3=rebill (103-A3)
    bin_number      VARCHAR(10) NOT NULL,     -- 101-A1
    pcn             VARCHAR(20),              -- 104-A4
    -- Claim fields
    ndc             VARCHAR(11) NOT NULL,     -- 407-D7
    quantity        DECIMAL(10,3) NOT NULL,   -- 442-E7
    days_supply     INTEGER NOT NULL,         -- 405-D5
    daw_code        VARCHAR(2) NOT NULL,      -- 408-D8
    date_of_service DATE NOT NULL,            -- 401-D1
    -- Pricing submitted
    ingredient_cost_submitted DECIMAL(10,2),  -- 409-D9
    dispensing_fee_submitted  DECIMAL(10,2),  -- 412-DC
    usual_customary_charge    DECIMAL(10,2),  -- 426-DQ
    -- Response fields
    status          VARCHAR(20) NOT NULL DEFAULT 'pending' CHECK (status IN (
        'pending', 'paid', 'rejected', 'reversed', 'duplicate'
    )),
    response_code   VARCHAR(5),               -- Response Status (501-F1)
    reject_codes    VARCHAR(100)[],           -- Reject Code array (511-FB)
    ingredient_cost_paid DECIMAL(10,2),       -- 505-F5
    dispensing_fee_paid  DECIMAL(10,2),       -- 507-F7
    patient_pay_amount   DECIMAL(10,2),       -- 518-FI
    total_paid      DECIMAL(10,2),
    -- Tracking
    ncpdp_version   VARCHAR(10) DEFAULT 'D.0', -- 'D.0' or 'F6'
    switch_name     VARCHAR(50),
    submitted_at    TIMESTAMPTZ,
    responded_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_claims_dispensing ON claims(dispensing_id);
CREATE INDEX idx_claims_status ON claims(status) WHERE status = 'pending';
CREATE INDEX idx_claims_date ON claims(date_of_service);
```

## Prior Authorization

```sql
CREATE TABLE prior_authorizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    prescription_id UUID NOT NULL REFERENCES prescriptions(id),
    patient_id      UUID NOT NULL REFERENCES patients(id),
    insurance_id    UUID NOT NULL REFERENCES patient_insurance(id),
    -- PA details
    pa_number       VARCHAR(50),
    pa_type         VARCHAR(30) CHECK (pa_type IN ('pharmacy_benefit', 'medical_benefit')),
    status          VARCHAR(30) NOT NULL DEFAULT 'initiated' CHECK (status IN (
        'initiated', 'submitted', 'pended', 'approved', 'denied', 'appealed', 'expired'
    )),
    -- Submission details
    submission_method VARCHAR(30),            -- 'ncpdp_script_epa', 'fhir_pas', 'fax', 'phone', 'portal'
    fhir_claim_id   VARCHAR(100),            -- Da Vinci PAS Claim resource ID
    -- AI automation fields
    ai_generated    BOOLEAN DEFAULT FALSE,
    ai_clinical_data_extracted TEXT,          -- Clinical justification extracted by AI
    -- Dates
    submitted_at    TIMESTAMPTZ,
    decision_at     TIMESTAMPTZ,
    effective_date  DATE,
    expiration_date DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_pa_prescription ON prior_authorizations(prescription_id);
CREATE INDEX idx_pa_status ON prior_authorizations(status) WHERE status NOT IN ('approved', 'denied', 'expired');
```

## Inventory Management

```sql
CREATE TABLE inventory (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    location_id     UUID NOT NULL REFERENCES pharmacy_locations(id),
    drug_package_id UUID NOT NULL REFERENCES drug_packages(id),
    ndc             VARCHAR(11) NOT NULL,
    quantity_on_hand DECIMAL(10,2) NOT NULL DEFAULT 0,
    reorder_point   DECIMAL(10,2),
    reorder_quantity DECIMAL(10,2),
    par_level       DECIMAL(10,2),           -- Target stock level
    unit_cost       DECIMAL(10,4),           -- Current acquisition cost
    lot_number      VARCHAR(50),
    expiration_date DATE,
    last_count_date DATE,
    last_dispensed_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(location_id, drug_package_id, lot_number)
);

CREATE TABLE inventory_transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    inventory_id    UUID NOT NULL REFERENCES inventory(id),
    location_id     UUID NOT NULL REFERENCES pharmacy_locations(id),
    transaction_type VARCHAR(30) NOT NULL CHECK (transaction_type IN (
        'received', 'dispensed', 'returned', 'adjustment', 'transfer_in',
        'transfer_out', 'waste', 'destroyed', 'cycle_count'
    )),
    quantity_change DECIMAL(10,2) NOT NULL,   -- Positive for in, negative for out
    quantity_after  DECIMAL(10,2) NOT NULL,
    reference_id    UUID,                     -- Links to dispensing_id or purchase_order_id
    reason          TEXT,
    performed_by    UUID REFERENCES users(id),
    witnessed_by    UUID REFERENCES users(id), -- Required for controlled substances
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_inventory_location_ndc ON inventory(location_id, ndc);
CREATE INDEX idx_inventory_reorder ON inventory(location_id) WHERE quantity_on_hand <= reorder_point;
CREATE INDEX idx_inventory_tx_inventory ON inventory_transactions(inventory_id);
CREATE INDEX idx_inventory_tx_date ON inventory_transactions(location_id, created_at);
```

## Controlled Substance Tracking

```sql
CREATE TABLE controlled_substance_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    location_id     UUID NOT NULL REFERENCES pharmacy_locations(id),
    drug_package_id UUID NOT NULL REFERENCES drug_packages(id),
    dea_schedule    VARCHAR(5) NOT NULL REFERENCES dea_schedules(code),
    -- Action tracking
    action          VARCHAR(30) NOT NULL CHECK (action IN (
        'received', 'dispensed', 'returned_to_stock', 'destroyed',
        'transferred', 'count_verified', 'discrepancy_found'
    )),
    quantity        DECIMAL(10,2) NOT NULL,
    balance_after   DECIMAL(10,2) NOT NULL,
    -- Chain of custody
    performed_by    UUID NOT NULL REFERENCES users(id),
    witnessed_by    UUID REFERENCES users(id),
    -- References
    prescription_id UUID REFERENCES prescriptions(id),
    dispensing_id   UUID REFERENCES dispensings(id),
    -- PDMP reporting
    pdmp_reported   BOOLEAN DEFAULT FALSE,
    pdmp_report_date TIMESTAMPTZ,
    -- Audit
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_cs_log_location ON controlled_substance_log(location_id, created_at);
CREATE INDEX idx_cs_log_drug ON controlled_substance_log(drug_package_id);
CREATE INDEX idx_cs_log_pdmp ON controlled_substance_log(pdmp_reported) WHERE pdmp_reported = FALSE;
```

## Clinical Services

```sql
CREATE TABLE clinical_services (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    location_id     UUID NOT NULL REFERENCES pharmacy_locations(id),
    patient_id      UUID NOT NULL REFERENCES patients(id),
    pharmacist_id   UUID NOT NULL REFERENCES users(id),
    service_type    VARCHAR(50) NOT NULL CHECK (service_type IN (
        'immunization', 'mtm', 'point_of_care_test', 'counseling',
        'med_sync', 'med_reconciliation', 'chronic_care'
    )),
    -- Immunization-specific
    vaccine_cvx_code VARCHAR(10),            -- CVX code for immunizations
    vaccine_ndc     VARCHAR(11),
    dose_number     INTEGER,
    administration_site VARCHAR(50),
    -- Documentation
    notes           TEXT,
    outcome         VARCHAR(50),
    billing_code    VARCHAR(20),             -- CPT code for clinical service billing
    -- Registry reporting
    registry_reported BOOLEAN DEFAULT FALSE,
    registry_name   VARCHAR(100),            -- State immunization registry name
    reported_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_clinical_services_patient ON clinical_services(patient_id);
CREATE INDEX idx_clinical_services_type ON clinical_services(service_type, created_at);
```

## Audit & Compliance

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    user_id         UUID,
    action          VARCHAR(50) NOT NULL,     -- 'view', 'create', 'update', 'delete', 'print', 'export'
    resource_type   VARCHAR(50) NOT NULL,     -- 'patient', 'prescription', 'dispensing', 'cs_log'
    resource_id     UUID,
    ip_address      INET,
    user_agent      VARCHAR(500),
    old_values      JSONB,                    -- Previous state for updates
    new_values      JSONB,                    -- New state for updates
    phi_accessed    BOOLEAN DEFAULT FALSE,    -- HIPAA PHI access flag
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Partitioned by month for performance
CREATE INDEX idx_audit_log_user ON audit_log(user_id, created_at);
CREATE INDEX idx_audit_log_resource ON audit_log(resource_type, resource_id);
CREATE INDEX idx_audit_log_phi ON audit_log(created_at) WHERE phi_accessed = TRUE;
```

## AI / ML Support Tables

```sql
CREATE TABLE adherence_predictions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id      UUID NOT NULL REFERENCES patients(id),
    prescription_id UUID REFERENCES prescriptions(id),
    risk_score      DECIMAL(5,4) NOT NULL,    -- 0.0 to 1.0
    risk_level      VARCHAR(20) NOT NULL,     -- 'low', 'medium', 'high'
    model_version   VARCHAR(50) NOT NULL,
    features_used   JSONB,                    -- Feature vector for explainability
    predicted_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    outreach_sent   BOOLEAN DEFAULT FALSE,
    outreach_method VARCHAR(20),              -- 'sms', 'email', 'phone', 'app_notification'
    outreach_sent_at TIMESTAMPTZ
);

CREATE TABLE inventory_forecasts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    location_id     UUID NOT NULL REFERENCES pharmacy_locations(id),
    drug_package_id UUID NOT NULL REFERENCES drug_packages(id),
    forecast_date   DATE NOT NULL,
    predicted_demand DECIMAL(10,2) NOT NULL,
    confidence_lower DECIMAL(10,2),
    confidence_upper DECIMAL(10,2),
    model_version   VARCHAR(50),
    shortage_alert  BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_adherence_patient ON adherence_predictions(patient_id);
CREATE INDEX idx_adherence_risk ON adherence_predictions(risk_level) WHERE outreach_sent = FALSE;
CREATE INDEX idx_forecast_location ON inventory_forecasts(location_id, forecast_date);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Identity & Multi-Tenancy | 2 | organizations, pharmacy_locations |
| Users & Access Control | 5 | users, roles, permissions, role_permissions, user_roles, user_locations |
| Patient Management | 3 | patients, patient_allergies, patient_insurance |
| Drug Master Data | 4 | drugs, drug_packages, drug_ingredients, drug_serialization |
| Drug Interactions | 1 | drug_interactions |
| Prescriber Management | 1 | prescribers |
| Prescription & Dispensing | 3 | prescriptions, dispensings, dur_alerts |
| Insurance Claims | 1 | claims |
| Prior Authorization | 1 | prior_authorizations |
| Inventory | 2 | inventory, inventory_transactions |
| Controlled Substances | 1 | controlled_substance_log |
| Clinical Services | 1 | clinical_services |
| Audit & Compliance | 1 | audit_log |
| AI/ML Support | 2 | adherence_predictions, inventory_forecasts |
| **Total** | **28** | |

---

## Key Design Decisions

1. **UUID primary keys everywhere** — enables distributed ID generation across multi-location deployments without coordination, and aligns with FHIR resource ID conventions.

2. **Separate `drugs` and `drug_packages` tables** — reflects the ISO 11616 (IDMP) hierarchy: a clinical drug concept (RxNorm level) can have many NDC-level packages. This separation supports generic substitution, multi-source drug tracking, and AWP/WAC pricing at the package level.

3. **NCPDP field references in claims table** — column comments reference specific NCPDP field numbers (e.g., 407-D7, 408-D8) to make standards compliance auditable by schema inspection.

4. **Controlled substance log as a separate table** — DEA 21 CFR 1300-1321 requires chain-of-custody documentation distinct from general dispensing records. The witnessed_by field supports two-person verification requirements.

5. **DUR alerts linked to dispensings, not prescriptions** — alerts fire at dispensing time when the full context (patient medication list, allergies, lab values) is available. The `ai_confidence` field supports AI-predicted interactions alongside rule-based alerts.

6. **Insurance data stored per-patient, referenced by claims** — mirrors NCPDP Telecommunication Standard structure where BIN/PCN/Group/Member ID fields are part of the claim but sourced from the patient's coverage record.

7. **Audit log with JSONB old/new values** — captures state changes for HIPAA compliance without requiring per-table trigger functions. The `phi_accessed` flag enables focused HIPAA access reporting.

8. **Inventory tracked by location + NDC + lot** — supports DSCSA serialization requirements and enables lot-level recall management. The `witnessed_by` field on inventory transactions supports controlled substance count verification.

9. **AI tables are read-model-like** — adherence predictions and inventory forecasts are computed asynchronously and stored for operational use, keeping AI processing separate from transactional workflows.

10. **Multi-tenant via organization_id foreign keys** — supports chain pharmacies with multiple locations under one organization, while keeping the schema simple enough for single-location independents. Row-level security policies can be layered on top for stronger isolation.
