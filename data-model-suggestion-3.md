# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Pharmacy Management System · Created: 2026-05-19

## Philosophy

This model uses a relational backbone for core entities and workflows but stores variable, jurisdiction-specific, and rapidly evolving data in PostgreSQL JSONB columns. The core dispensing workflow (prescriptions, dispensings, claims, inventory) is fully relational with proper foreign keys and constraints. But fields that vary by state pharmacy board regulations, payer-specific claim requirements, clinical service documentation, and AI model outputs are stored as structured JSONB rather than requiring schema migrations for every variation.

This hybrid approach is common in modern healthcare SaaS platforms that must operate across multiple US states (each with different PDMP reporting rules, immunization registry formats, and controlled substance regulations) and multiple payer configurations (each PBM has its own payer sheet with different required/optional NCPDP D.0 fields). Rather than maintaining 50 state-specific columns or hundreds of payer-specific fields, the JSONB approach stores this variability in validated, indexed JSON structures alongside the relational core.

This philosophy also supports rapid MVP development: the relational core handles the 80% of fields that are universal, while JSONB allows the remaining 20% of fields to evolve without DDL migrations. As patterns stabilize, frequently-queried JSONB fields can be promoted to proper columns.

**Best for:** Teams building a multi-state, multi-payer pharmacy platform who need rapid iteration speed and flexibility to handle jurisdiction-specific requirements without constant schema migrations.

**Trade-offs:**
- (+) Fast development — new payer-specific or state-specific fields don't require ALTER TABLE
- (+) Handles US state regulatory variance elegantly (50 states, 50 sets of PDMP rules)
- (+) JSONB GIN indexes provide fast containment queries on variable fields
- (+) Core workflow integrity maintained via relational constraints on universal fields
- (+) Natural fit for clinical service documentation where schema varies by service type
- (-) JSONB fields lack database-level NOT NULL, UNIQUE, and FK constraints — must validate in application
- (-) Harder to enforce referential integrity within JSONB structures
- (-) Complex JSONB queries can be slower than equivalent relational JOINs
- (-) Schema documentation must be maintained separately (JSON Schema definitions alongside DDL)
- (-) Risk of "JSONB creep" — discipline required to keep core fields relational

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| NCPDP SCRIPT v2022011/v2023011 | Core NEWRX fields are relational; specialty Rx extensions, structured SIG codes, and PA data in JSONB. |
| NCPDP Telecommunication D.0/F6 | Universal claim fields relational; payer-specific additional fields in `payer_specific_data JSONB`. |
| HL7 FHIR R4 | FHIR resource extensions map naturally to JSONB; `fhir_extensions JSONB` holds extension data. |
| DEA 21 CFR 1300-1321 | Controlled substance fields are fully relational (no JSONB) for regulatory auditability. |
| HIPAA | PHI fields relational with proper access controls; supplemental clinical data in JSONB with same RLS policies. |
| State PDMP Regulations | State-specific reporting fields stored in `pdmp_data JSONB` — different states require different fields. |
| ISO 11616 (IDMP) | Drug identification hierarchy in relational tables; supplemental IDMP attributes in JSONB. |
| GS1/DSCSA | Serialization fields relational; extended verification metadata in JSONB. |
| USP 795/797/800 | Compounding documentation varies widely by formulation — JSONB accommodates variable worksheets. |

---

## Multi-Tenancy & Organization (Relational Core with RLS)

```sql
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    org_type        VARCHAR(50) NOT NULL,
    dea_number      VARCHAR(20),
    npi             VARCHAR(10),
    ncpdp_id        VARCHAR(10),
    -- Configuration stored as JSONB for flexibility
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example:
    -- {
    --   "default_daw_code": "0",
    --   "auto_refill_enabled": true,
    --   "label_printer_type": "zebra_zd620",
    --   "workflow_steps": ["data_entry", "dur_review", "pharmacist_verify", "fill", "final_check"],
    --   "state_regulations": {
    --     "pdmp_check_required": true,
    --     "counseling_mandatory": true,
    --     "tech_check_tech_allowed": false
    --   }
    -- }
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
    state_code      CHAR(2) NOT NULL,
    address         JSONB NOT NULL,
    -- address example:
    -- {
    --   "line1": "123 Main St",
    --   "line2": "Suite 100",
    --   "city": "Rochester",
    --   "state": "NY",
    --   "zip": "14604",
    --   "phone": "585-555-0100",
    --   "fax": "585-555-0101"
    -- }
    operating_hours JSONB,
    -- operating_hours example:
    -- {
    --   "monday": {"open": "08:00", "close": "21:00"},
    --   "sunday": {"open": "10:00", "close": "18:00"}
    -- }
    state_config    JSONB NOT NULL DEFAULT '{}',
    -- state_config example (varies by state):
    -- {
    --   "pdmp_gateway": "appriss_pmpinterconnect",
    --   "pdmp_state_code": "NY",
    --   "immunization_registry_url": "https://nysiis.health.ny.gov/",
    --   "tech_ratio": 4,
    --   "pharmacist_lunch_break_required": true,
    --   "naloxone_standing_order": true
    -- }
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Row-Level Security for multi-tenant isolation
ALTER TABLE pharmacy_locations ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON pharmacy_locations
    USING (organization_id = current_setting('app.current_org_id')::uuid);

CREATE INDEX idx_locations_org ON pharmacy_locations(organization_id);
```

## Users & RBAC

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    email           VARCHAR(255) NOT NULL,
    password_hash   VARCHAR(255) NOT NULL,
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    user_type       VARCHAR(30) NOT NULL,
    -- Credentials as JSONB (varies by user type)
    credentials     JSONB NOT NULL DEFAULT '{}',
    -- credentials example for pharmacist:
    -- {
    --   "npi": "1234567890",
    --   "dea_number": "AB1234567",
    --   "state_licenses": [
    --     {"state": "NY", "number": "PHM-12345", "expiry": "2027-06-30"},
    --     {"state": "NJ", "number": "PHM-67890", "expiry": "2027-12-31"}
    --   ],
    --   "epcs_certified": true,
    --   "immunization_certified": true,
    --   "mfa_method": "totp"
    -- }
    permissions     JSONB NOT NULL DEFAULT '[]',
    -- permissions example:
    -- ["rx.dispense", "rx.verify", "cs.access", "cs.count", "inventory.adjust", "reports.view"]
    is_active       BOOLEAN DEFAULT TRUE,
    mfa_enabled     BOOLEAN DEFAULT FALSE,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(organization_id, email)
);

ALTER TABLE users ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON users
    USING (organization_id = current_setting('app.current_org_id')::uuid);

CREATE INDEX idx_users_org ON users(organization_id);
```

## Patients

```sql
CREATE TABLE patients (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    -- Core relational fields (universal, always needed)
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    date_of_birth   DATE NOT NULL,
    gender          VARCHAR(20),
    phone_primary   VARCHAR(20),
    email           VARCHAR(255),
    -- Address as JSONB (supports international formats)
    address         JSONB,
    -- Demographics and clinical data that varies
    demographics    JSONB NOT NULL DEFAULT '{}',
    -- demographics example:
    -- {
    --   "middle_name": "James",
    --   "preferred_language": "es",
    --   "race": "white",
    --   "ethnicity": "hispanic",
    --   "pregnancy_status": null,
    --   "smoking_status": "former_smoker",
    --   "weight_kg": 82.5,
    --   "height_cm": 175,
    --   "renal_function": {
    --     "creatinine": 1.2,
    --     "egfr": 68,
    --     "measured_date": "2026-04-15"
    --   }
    -- }
    -- Insurance stored as JSONB array (patients often have multiple coverages)
    insurance       JSONB NOT NULL DEFAULT '[]',
    -- insurance example:
    -- [
    --   {
    --     "plan_name": "Aetna Choice POS",
    --     "bin": "004336",
    --     "pcn": "ADV",
    --     "group_number": "RX5678",
    --     "member_id": "W123456789",
    --     "person_code": "01",
    --     "relationship": "self",
    --     "is_primary": true,
    --     "effective_date": "2026-01-01",
    --     "pbm": "CVS Caremark"
    --   }
    -- ]
    -- Allergies as JSONB array
    allergies       JSONB NOT NULL DEFAULT '[]',
    -- allergies example:
    -- [
    --   {
    --     "allergen": "Penicillin",
    --     "type": "drug_class",
    --     "rxcui": "70618",
    --     "reaction": "Anaphylaxis",
    --     "severity": "life_threatening",
    --     "reported_date": "2020-03-15"
    --   }
    -- ]
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

ALTER TABLE patients ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON patients
    USING (organization_id = current_setting('app.current_org_id')::uuid);

CREATE INDEX idx_patients_org_name ON patients(organization_id, last_name, first_name);
CREATE INDEX idx_patients_dob ON patients(date_of_birth);
-- GIN index on allergies for drug-allergy checking
CREATE INDEX idx_patients_allergies ON patients USING GIN (allergies jsonb_path_ops);
-- GIN index on insurance for BIN/PCN lookups
CREATE INDEX idx_patients_insurance ON patients USING GIN (insurance jsonb_path_ops);
```

## Drug Master Data

```sql
CREATE TABLE drugs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rxcui           VARCHAR(20),
    ndc             VARCHAR(11),              -- Primary NDC for this product
    gtin            VARCHAR(14),              -- GS1 GTIN for DSCSA
    name            VARCHAR(500) NOT NULL,
    brand_name      VARCHAR(500),
    strength        VARCHAR(100),
    dose_form       VARCHAR(100),
    route           VARCHAR(50),
    dea_schedule    VARCHAR(5),
    manufacturer    VARCHAR(255),
    -- Extended drug data as JSONB
    drug_data       JSONB NOT NULL DEFAULT '{}',
    -- drug_data example:
    -- {
    --   "therapeutic_class": "ACE Inhibitor",
    --   "ahfs_class": "24:32.04",
    --   "orange_book_code": "AB",
    --   "unit_dose_available": true,
    --   "refrigeration_required": false,
    --   "tall_man_lettering": "lisinoPRIL",
    --   "look_alike_sound_alike": ["lisinopril/fosinopril"],
    --   "package_sizes": [
    --     {"ndc": "00093071001", "size": 100, "unit": "EA", "awp": 0.15},
    --     {"ndc": "00093071005", "size": 500, "unit": "EA", "awp": 0.12},
    --     {"ndc": "00093071010", "size": 1000, "unit": "EA", "awp": 0.10}
    --   ],
    --   "ingredients": [
    --     {"name": "Lisinopril", "rxcui": "29046", "strength": "10", "unit": "mg"}
    --   ],
    --   "idmp": {
    --     "mpid": "...",
    --     "phpid": "..."
    --   }
    -- }
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_drugs_rxcui ON drugs(rxcui);
CREATE INDEX idx_drugs_ndc ON drugs(ndc);
CREATE INDEX idx_drugs_gtin ON drugs(gtin);
CREATE INDEX idx_drugs_name ON drugs USING GIN (to_tsvector('english', name));
-- GIN index for searching within package_sizes NDCs
CREATE INDEX idx_drugs_data ON drugs USING GIN (drug_data jsonb_path_ops);
```

## Prescribers

```sql
CREATE TABLE prescribers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    npi             VARCHAR(10) NOT NULL,
    dea_number      VARCHAR(20),
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    suffix          VARCHAR(20),
    -- Extended prescriber data as JSONB
    prescriber_data JSONB NOT NULL DEFAULT '{}',
    -- prescriber_data example:
    -- {
    --   "specialty": "Internal Medicine",
    --   "phone": "585-555-0200",
    --   "fax": "585-555-0201",
    --   "address": {
    --     "line1": "456 Medical Dr",
    --     "city": "Rochester",
    --     "state": "NY",
    --     "zip": "14620"
    --   },
    --   "spi": "SPI123456",
    --   "state_licenses": [
    --     {"state": "NY", "number": "MD-12345", "active": true}
    --   ],
    --   "dea_schedules_authorized": ["II", "III", "IV", "V"],
    --   "epcs_enabled": true
    -- }
    is_active       BOOLEAN DEFAULT TRUE,
    last_verified_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_prescribers_npi ON prescribers(npi);
CREATE INDEX idx_prescribers_dea ON prescribers(dea_number);
```

## Prescriptions & Dispensings

```sql
CREATE TABLE prescriptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    location_id     UUID NOT NULL REFERENCES pharmacy_locations(id),
    rx_number       VARCHAR(20) NOT NULL,
    patient_id      UUID NOT NULL REFERENCES patients(id),
    prescriber_id   UUID NOT NULL REFERENCES prescribers(id),
    drug_id         UUID NOT NULL REFERENCES drugs(id),
    -- Core relational fields (universal across all prescriptions)
    quantity_prescribed DECIMAL(10,2) NOT NULL,
    days_supply     INTEGER NOT NULL,
    refills_authorized INTEGER NOT NULL DEFAULT 0,
    refills_remaining INTEGER NOT NULL DEFAULT 0,
    sig_text        TEXT NOT NULL,
    daw_code        VARCHAR(2) NOT NULL DEFAULT '0',
    origin          VARCHAR(30) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'received',
    is_controlled   BOOLEAN DEFAULT FALSE,
    dea_schedule    VARCHAR(5),
    written_date    DATE NOT NULL,
    expiration_date DATE,
    received_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_filled_at  TIMESTAMPTZ,
    -- Variable/extended data as JSONB
    rx_data         JSONB NOT NULL DEFAULT '{}',
    -- rx_data example:
    -- {
    --   "script_message_id": "MSG-20260519-XYZ",
    --   "sig_code": "TAKE1TABPOQD",
    --   "diagnosis_codes": ["I10", "E11.9"],
    --   "quantity_unit": "EA",
    --   "supervising_prescriber_npi": null,
    --   "specialty_rx": {
    --     "is_specialty": false,
    --     "rems_program": null,
    --     "limited_distribution": false
    --   },
    --   "transfer_history": [],
    --   "epcs_data": {
    --     "verified": true,
    --     "verification_method": "two_factor",
    --     "verified_at": "2026-05-19T10:00:00Z"
    --   }
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE dispensings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    prescription_id UUID NOT NULL REFERENCES prescriptions(id),
    location_id     UUID NOT NULL REFERENCES pharmacy_locations(id),
    fill_number     INTEGER NOT NULL DEFAULT 0,
    -- Core relational fields
    drug_id         UUID NOT NULL REFERENCES drugs(id),
    ndc_dispensed   VARCHAR(11) NOT NULL,
    quantity_dispensed DECIMAL(10,2) NOT NULL,
    days_supply     INTEGER NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
    -- Workflow tracking
    entered_by      UUID REFERENCES users(id),
    verified_by     UUID REFERENCES users(id),
    dispensed_by    UUID REFERENCES users(id),
    -- Pricing (relational — used in every claim)
    acquisition_cost DECIMAL(10,2),
    dispensing_fee   DECIMAL(10,2),
    usual_customary  DECIMAL(10,2),
    patient_copay    DECIMAL(10,2),
    -- Timestamps
    when_prepared    TIMESTAMPTZ,
    when_handed_over TIMESTAMPTZ,
    -- Variable dispensing data
    dispensing_data  JSONB NOT NULL DEFAULT '{}',
    -- dispensing_data example:
    -- {
    --   "generic_substituted": true,
    --   "generic_substitution_reason": "patient_requested",
    --   "lot_number": "LOT20260101",
    --   "expiration_date": "2027-12-31",
    --   "serial_number": "SER-ABC-123",
    --   "counseling": {
    --     "completed": true,
    --     "counseled_by": "uuid-...",
    --     "method": "face_to_face",
    --     "topics": ["new_medication", "side_effects", "food_interactions"]
    --   },
    --   "delivery": {
    --     "method": "pickup",
    --     "signature_url": "/signatures/disp-uuid.png"
    --   },
    --   "dur_alerts": [
    --     {
    --       "type": "drug_drug",
    --       "severity": "moderate",
    --       "drug_a_rxcui": "197361",
    --       "drug_b_rxcui": "29046",
    --       "description": "Lisinopril + Potassium: increased hyperkalemia risk",
    --       "source": "drugbank",
    --       "outcome": "overridden",
    --       "overridden_by": "uuid-...",
    --       "override_reason": "Physician aware, monitoring potassium levels"
    --     }
    --   ],
    --   "ai_interaction_check": {
    --     "model_version": "ddi-gnn-v2.1",
    --     "novel_interactions_found": 0,
    --     "confidence": 0.95
    --   }
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

ALTER TABLE prescriptions ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON prescriptions
    USING (organization_id = current_setting('app.current_org_id')::uuid);

CREATE INDEX idx_rx_patient ON prescriptions(patient_id);
CREATE INDEX idx_rx_location ON prescriptions(location_id);
CREATE INDEX idx_rx_number ON prescriptions(organization_id, rx_number);
CREATE INDEX idx_rx_status ON prescriptions(status) WHERE status NOT IN ('dispensed', 'cancelled', 'expired');
CREATE INDEX idx_disp_rx ON dispensings(prescription_id);
CREATE INDEX idx_disp_status ON dispensings(status) WHERE status NOT IN ('picked_up', 'reversed');
CREATE INDEX idx_disp_data ON dispensings USING GIN (dispensing_data jsonb_path_ops);
```

## Claims

```sql
CREATE TABLE claims (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dispensing_id   UUID NOT NULL REFERENCES dispensings(id),
    -- Core NCPDP D.0 fields (relational — needed for every claim)
    transaction_code VARCHAR(5) NOT NULL,
    bin_number      VARCHAR(10) NOT NULL,
    pcn             VARCHAR(20),
    ndc             VARCHAR(11) NOT NULL,
    quantity        DECIMAL(10,3) NOT NULL,
    days_supply     INTEGER NOT NULL,
    daw_code        VARCHAR(2) NOT NULL,
    date_of_service DATE NOT NULL,
    -- Core pricing/response
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    ingredient_cost_submitted DECIMAL(10,2),
    dispensing_fee_submitted  DECIMAL(10,2),
    total_paid      DECIMAL(10,2),
    patient_pay     DECIMAL(10,2),
    reject_codes    TEXT[],
    submitted_at    TIMESTAMPTZ,
    responded_at    TIMESTAMPTZ,
    -- Payer-specific fields (varies by PBM/payer sheet)
    payer_data      JSONB NOT NULL DEFAULT '{}',
    -- payer_data example:
    -- {
    --   "ncpdp_version": "D.0",
    --   "group_number": "RX5678",
    --   "member_id": "W123456789",
    --   "person_code": "01",
    --   "other_coverage_code": "08",
    --   "compound_code": "1",
    --   "professional_service_code": "MA",
    --   "submission_clarification": "07",
    --   "response_data": {
    --     "response_code": "A",
    --     "ingredient_cost_paid": 3.00,
    --     "dispensing_fee_paid": 10.25,
    --     "copay_amount": 5.00,
    --     "message": "Claim paid"
    --   },
    --   "340b": {
    --     "is_340b": false,
    --     "covered_entity_id": null
    --   }
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_claims_dispensing ON claims(dispensing_id);
CREATE INDEX idx_claims_status ON claims(status) WHERE status IN ('pending', 'rejected');
CREATE INDEX idx_claims_date ON claims(date_of_service);
```

## Inventory

```sql
CREATE TABLE inventory (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    location_id     UUID NOT NULL REFERENCES pharmacy_locations(id),
    drug_id         UUID NOT NULL REFERENCES drugs(id),
    ndc             VARCHAR(11) NOT NULL,
    -- Core relational fields
    quantity_on_hand DECIMAL(10,2) NOT NULL DEFAULT 0,
    reorder_point   DECIMAL(10,2),
    par_level       DECIMAL(10,2),
    unit_cost       DECIMAL(10,4),
    -- Lot and serialization (DSCSA)
    lot_data        JSONB NOT NULL DEFAULT '[]',
    -- lot_data example:
    -- [
    --   {
    --     "lot_number": "LOT20260101",
    --     "expiration_date": "2027-12-31",
    --     "quantity": 500,
    --     "serial_numbers": ["SER-001", "SER-002"],
    --     "received_date": "2026-05-01",
    --     "verified": true,
    --     "gtin": "00300930710013"
    --   }
    -- ]
    -- AI forecast data
    forecast_data   JSONB,
    -- forecast_data example:
    -- {
    --   "predicted_daily_demand": 12.5,
    --   "days_until_stockout": 40,
    --   "recommended_order_qty": 500,
    --   "shortage_risk": false,
    --   "model_version": "inv-forecast-v1.3",
    --   "updated_at": "2026-05-19T00:00:00Z"
    -- }
    last_dispensed_at TIMESTAMPTZ,
    last_counted_at  TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(location_id, ndc)
);

CREATE TABLE inventory_transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    inventory_id    UUID NOT NULL REFERENCES inventory(id),
    location_id     UUID NOT NULL REFERENCES pharmacy_locations(id),
    transaction_type VARCHAR(30) NOT NULL,
    quantity_change DECIMAL(10,2) NOT NULL,
    quantity_after  DECIMAL(10,2) NOT NULL,
    performed_by    UUID REFERENCES users(id),
    witnessed_by    UUID REFERENCES users(id),
    reference_id    UUID,
    -- Extended transaction details
    details         JSONB NOT NULL DEFAULT '{}',
    -- details example (for controlled substance):
    -- {
    --   "dea_schedule": "II",
    --   "lot_number": "LOT20260101",
    --   "serial_number": "SER-001",
    --   "reason": "Dispensed to patient",
    --   "prescription_id": "uuid-...",
    --   "pdmp_reported": true,
    --   "pdmp_report_date": "2026-05-19T14:30:00Z"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_inv_location_ndc ON inventory(location_id, ndc);
CREATE INDEX idx_inv_reorder ON inventory(location_id) WHERE quantity_on_hand <= reorder_point;
CREATE INDEX idx_inv_tx_inventory ON inventory_transactions(inventory_id);
CREATE INDEX idx_inv_tx_date ON inventory_transactions(location_id, created_at);
```

## Prior Authorization

```sql
CREATE TABLE prior_authorizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    prescription_id UUID NOT NULL REFERENCES prescriptions(id),
    patient_id      UUID NOT NULL REFERENCES patients(id),
    -- Core fields
    status          VARCHAR(30) NOT NULL DEFAULT 'initiated',
    pa_number       VARCHAR(50),
    submission_method VARCHAR(30),
    submitted_at    TIMESTAMPTZ,
    decision_at     TIMESTAMPTZ,
    effective_date  DATE,
    expiration_date DATE,
    -- PA details vary significantly by payer and drug
    pa_data         JSONB NOT NULL DEFAULT '{}',
    -- pa_data example:
    -- {
    --   "pa_type": "pharmacy_benefit",
    --   "payer_name": "Aetna",
    --   "bin": "004336",
    --   "questions_answered": [
    --     {"question": "Has patient tried generic alternative?", "answer": "Yes, failed trial of lisinopril"},
    --     {"question": "Diagnosis code", "answer": "I10"}
    --   ],
    --   "clinical_data_extracted": {
    --     "diagnosis": ["I10", "E11.9"],
    --     "lab_results": [{"test": "A1c", "value": 7.2, "date": "2026-04-01"}],
    --     "failed_therapies": ["lisinopril", "amlodipine"]
    --   },
    --   "ai_generated": true,
    --   "ai_model_version": "pa-agent-v1.0",
    --   "fhir_claim_id": "claim-uuid-...",
    --   "denial_reason": null,
    --   "appeal": null
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_pa_rx ON prior_authorizations(prescription_id);
CREATE INDEX idx_pa_status ON prior_authorizations(status) WHERE status NOT IN ('approved', 'denied', 'expired');
```

## Clinical Services

```sql
CREATE TABLE clinical_services (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    location_id     UUID NOT NULL REFERENCES pharmacy_locations(id),
    patient_id      UUID NOT NULL REFERENCES patients(id),
    pharmacist_id   UUID NOT NULL REFERENCES users(id),
    service_type    VARCHAR(50) NOT NULL,
    -- Service documentation varies entirely by type — JSONB is ideal
    service_data    JSONB NOT NULL,
    -- service_data example (immunization):
    -- {
    --   "vaccine_name": "Influenza Vaccine, Quadrivalent",
    --   "cvx_code": "197",
    --   "ndc": "49281062315",
    --   "lot_number": "UJ562A",
    --   "expiration_date": "2026-12-31",
    --   "dose_number": 1,
    --   "dose_amount": "0.5 mL",
    --   "route": "intramuscular",
    --   "site": "left deltoid",
    --   "vis_date": "2026-08-01",
    --   "consent_obtained": true,
    --   "adverse_reaction": null,
    --   "registry_reported": true,
    --   "registry_name": "NYSIIS",
    --   "reported_at": "2026-05-19T15:00:00Z"
    -- }
    -- service_data example (MTM):
    -- {
    --   "mtm_type": "comprehensive_medication_review",
    --   "medications_reviewed": 8,
    --   "drug_therapy_problems": [
    --     {"type": "unnecessary_therapy", "drug": "Omeprazole", "recommendation": "Discontinue after 8 weeks"}
    --   ],
    --   "patient_goals": ["Reduce pill burden", "Improve BP control"],
    --   "follow_up_date": "2026-06-19",
    --   "time_spent_minutes": 45,
    --   "billing_code": "99605"
    -- }
    billing_code    VARCHAR(20),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_cs_patient ON clinical_services(patient_id);
CREATE INDEX idx_cs_type ON clinical_services(service_type, created_at);
CREATE INDEX idx_cs_data ON clinical_services USING GIN (service_data jsonb_path_ops);
```

## Audit Log

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    user_id         UUID,
    action          VARCHAR(50) NOT NULL,
    resource_type   VARCHAR(50) NOT NULL,
    resource_id     UUID,
    ip_address      INET,
    changes         JSONB,                    -- {old: {...}, new: {...}}
    phi_accessed    BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
) PARTITION BY RANGE (created_at);

-- Create monthly partitions
-- CREATE TABLE audit_log_2026_05 PARTITION OF audit_log
--     FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');

CREATE INDEX idx_audit_user ON audit_log(user_id, created_at);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id);
```

## AI / ML Tables

```sql
CREATE TABLE ai_predictions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    prediction_type VARCHAR(50) NOT NULL,     -- 'adherence', 'interaction', 'demand_forecast'
    subject_id      UUID NOT NULL,            -- patient_id, drug_id, or location_id
    subject_type    VARCHAR(30) NOT NULL,     -- 'patient', 'drug', 'location'
    -- All prediction data in JSONB (varies by model)
    prediction      JSONB NOT NULL,
    -- adherence example:
    -- {
    --   "risk_score": 0.78,
    --   "risk_level": "high",
    --   "factors": ["missed_2_refills", "new_medication", "polypharmacy_8_drugs"],
    --   "recommended_outreach": "phone",
    --   "outreach_sent": false
    -- }
    model_version   VARCHAR(50) NOT NULL,
    predicted_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at      TIMESTAMPTZ
);

CREATE INDEX idx_ai_subject ON ai_predictions(subject_type, subject_id);
CREATE INDEX idx_ai_type ON ai_predictions(prediction_type, predicted_at);
```

## Example JSONB Queries

```sql
-- Find patients allergic to penicillin
SELECT id, first_name, last_name
FROM patients
WHERE allergies @> '[{"allergen": "Penicillin"}]'::jsonb;

-- Find all drugs with available 500-count packages
SELECT id, name, ndc
FROM drugs
WHERE drug_data @> '{"package_sizes": [{"size": 500}]}'::jsonb;

-- Claims rejected with specific reject code
SELECT c.id, c.date_of_service, c.ndc, c.payer_data->'response_data'->>'message' AS message
FROM claims c
WHERE c.status = 'rejected'
  AND c.reject_codes @> ARRAY['70'];  -- Reject code 70 = product not covered

-- State-specific PDMP configuration
SELECT pl.name, pl.state_config->>'pdmp_gateway' AS pdmp_gateway
FROM pharmacy_locations pl
WHERE pl.state_config->>'pdmp_state_code' = 'NY';
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organization & Locations | 2 | organizations, pharmacy_locations (with RLS) |
| Users | 1 | users (RBAC via JSONB permissions) |
| Patients | 1 | patients (allergies, insurance, demographics in JSONB) |
| Drug Master Data | 1 | drugs (packages, ingredients in JSONB) |
| Prescribers | 1 | prescribers (extended data in JSONB) |
| Prescriptions & Dispensings | 2 | prescriptions, dispensings |
| Claims | 1 | claims (payer-specific data in JSONB) |
| Prior Authorization | 1 | prior_authorizations (PA details in JSONB) |
| Inventory | 2 | inventory, inventory_transactions |
| Clinical Services | 1 | clinical_services (fully JSONB-driven documentation) |
| Audit | 1 | audit_log (partitioned) |
| AI/ML | 1 | ai_predictions (multi-type via JSONB) |
| **Total** | **15** | Significantly fewer tables; variability handled by JSONB |

---

## Key Design Decisions

1. **Core workflow fields are relational; variable fields are JSONB** — prescription status, quantities, and dates are columns with constraints. But EPCS data, specialty Rx fields, and structured SIG codes live in `rx_data JSONB` because not every prescription needs them.

2. **Patient insurance and allergies as JSONB arrays** — eliminates 2 junction tables. Patients typically have 1-3 insurance plans and 0-10 allergies; JSONB arrays perform well at this scale and simplify the common query "get patient with all their data."

3. **DUR alerts embedded in dispensing JSONB** — alerts are always read in the context of their dispensing. Embedding them avoids a JOIN and keeps the alert/override decision co-located with the dispensing record.

4. **Clinical service documentation is 100% JSONB** — immunizations, MTM visits, and point-of-care tests have completely different data shapes. A single `service_data JSONB` column with `service_type` discriminator is cleaner than separate tables or a wide table with nullable columns.

5. **Row-Level Security for multi-tenant isolation** — RLS policies on core tables use `current_setting('app.current_org_id')` set at connection time. This provides database-level tenant isolation without requiring organization_id in every query WHERE clause.

6. **JSONB GIN indexes for common query patterns** — allergy checking, insurance lookup, and drug package searches all use GIN indexes on JSONB columns, enabling containment queries (`@>`) at near-relational speed.

7. **Payer-specific claim data in JSONB** — every PBM's payer sheet requires different optional NCPDP D.0 fields. Rather than 200+ nullable columns, payer-specific fields live in `payer_data JSONB` alongside the universal relational claim fields.

8. **AI predictions use a single polymorphic table** — adherence scores, interaction predictions, and demand forecasts all have different shapes but the same lifecycle (predict, store, expire). A single table with `prediction_type` discriminator and JSONB payload handles all model types.

9. **State configuration in location JSONB** — PDMP gateways, technician-to-pharmacist ratios, immunization registry URLs, and other state-specific rules live in `state_config JSONB` on the location table. Adding a new state's requirements is a data change, not a schema change.

10. **15 tables vs. 28+ in the normalized model** — the JSONB hybrid collapses patient sub-tables, drug sub-tables, and variable workflow data into fewer, richer tables. This reduces JOIN complexity for common workflows at the cost of weaker database-level constraints on JSONB content.
