# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Pharmacy Management System · Created: 2026-05-19

## Philosophy

This model pairs a conventional relational core for operational pharmacy workflows (dispensing, claims, inventory) with a property graph layer for the relationship-intensive aspects of pharmacy management: drug-drug interaction networks, patient medication graphs, prescriber-pharmacy relationship mapping, and clinical knowledge representation. The relational tables handle transactional CRUD, while the graph layer handles traversal-heavy queries that would otherwise require expensive recursive CTEs or denormalized relationship tables.

Graph databases have been adopted extensively in pharmaceutical and biomedical domains. PharMeBINet, a Neo4j-based pharmaceutical knowledge graph, integrates data from 48 sources into 2.8 million nodes and 15.8 million relationships across 66 entity types. AIMedGraph connects 30,000+ diseases, 26,000+ genes, 187,000+ genetic variants, and 2,800+ drugs with 621,000+ interaction edges. These knowledge graphs power drug-drug interaction prediction, drug repurposing, and pharmacovigilance — exactly the AI-native capabilities that differentiate this pharmacy management system from incumbents.

The implementation uses PostgreSQL for both layers: operational tables use standard relational design, while the graph is modeled using a `graph_nodes` / `graph_edges` adjacency table pattern (or, for teams preferring a dedicated graph engine, Neo4j alongside PostgreSQL). This avoids introducing a separate database for teams who want a single-engine deployment, while still enabling graph traversal queries via recursive CTEs or the Apache AGE PostgreSQL extension.

**Best for:** Teams building an AI-native pharmacy platform where drug interaction analysis, clinical knowledge graphs, and relationship-rich queries (e.g., prescribing network analysis, patient medication overlap, diversion detection) are central differentiators.

**Trade-offs:**
- (+) Drug-drug interaction queries are natural graph traversals — fast, expressive, and extendable
- (+) Patient medication graphs enable sophisticated adherence and polypharmacy analysis
- (+) Supports AI/ML features natively — graph neural networks operate directly on the graph structure
- (+) Prescriber-pharmacy relationship analysis for network health and diversion detection
- (+) Clinical knowledge graph can grow organically (new node/edge types) without schema changes
- (-) Two data models to maintain (relational + graph) — increased conceptual complexity
- (-) Graph query optimization requires specialized knowledge (Cypher or recursive CTEs)
- (-) Data synchronization between relational and graph layers must be carefully managed
- (-) PostgreSQL adjacency tables are less performant than dedicated graph databases (Neo4j) for deep traversals
- (-) Smaller pool of developers experienced with graph data modeling

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| RxNorm | Drug nodes in the graph use RxCUI as identifiers; RxNorm relationships (ingredient-of, brand-of, dose-form-of) become graph edges. |
| DrugBank | Drug-drug interaction data populates graph edges with severity, evidence level, and clinical effect attributes. |
| NCPDP SCRIPT | Prescription workflow in relational tables; SCRIPT transaction data creates edges between prescriber, patient, and drug nodes. |
| NCPDP Telecommunication D.0/F6 | Claims processing fully relational; claim data creates financial relationship edges in the graph. |
| HL7 FHIR R4 | FHIR MedicationRequest/MedicationDispense map to relational tables; FHIR resource references map to graph edges. |
| ISO 11616 (IDMP) | Drug product hierarchy (substance → product → package) modeled as graph node hierarchy with containment edges. |
| DEA 21 CFR 1300-1321 | Controlled substance chain of custody in relational tables; prescriber-patient-drug triangles in graph for diversion analysis. |
| ATC Classification | Anatomical Therapeutic Chemical classification as a graph hierarchy — enables therapeutic class-based interaction queries. |
| ICD-10-CM | Diagnosis codes as graph nodes; drug-indication edges link drugs to conditions they treat. |

---

## Relational Core (Operational Pharmacy Workflows)

### Organization & Users

```sql
CREATE TABLE organizations (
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

CREATE TABLE pharmacy_locations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            VARCHAR(255) NOT NULL,
    ncpdp_id        VARCHAR(10) UNIQUE,
    npi             VARCHAR(10),
    dea_number      VARCHAR(20),
    state_code      CHAR(2) NOT NULL,
    address_line1   VARCHAR(255),
    city            VARCHAR(100),
    zip_code        VARCHAR(10),
    phone           VARCHAR(20),
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    email           VARCHAR(255) NOT NULL,
    password_hash   VARCHAR(255) NOT NULL,
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    user_type       VARCHAR(30) NOT NULL,
    npi             VARCHAR(10),
    dea_number      VARCHAR(20),
    is_active       BOOLEAN DEFAULT TRUE,
    mfa_enabled     BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(organization_id, email)
);

CREATE INDEX idx_locations_org ON pharmacy_locations(organization_id);
CREATE INDEX idx_users_org ON users(organization_id);
```

### Patients

```sql
CREATE TABLE patients (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    date_of_birth   DATE NOT NULL,
    gender          VARCHAR(20),
    phone_primary   VARCHAR(20),
    email           VARCHAR(255),
    address_line1   VARCHAR(255),
    city            VARCHAR(100),
    state_code      CHAR(2),
    zip_code        VARCHAR(10),
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE patient_allergies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id      UUID NOT NULL REFERENCES patients(id),
    allergen_name   VARCHAR(255) NOT NULL,
    allergen_rxcui  VARCHAR(20),              -- Links to graph drug node
    reaction        VARCHAR(255),
    severity        VARCHAR(20),
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE patient_insurance (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id      UUID NOT NULL REFERENCES patients(id),
    bin_number      VARCHAR(10),
    pcn             VARCHAR(20),
    group_number    VARCHAR(20),
    member_id       VARCHAR(50),
    plan_name       VARCHAR(255),
    is_primary      BOOLEAN DEFAULT TRUE,
    effective_date  DATE,
    termination_date DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_patients_org_name ON patients(organization_id, last_name, first_name);
CREATE INDEX idx_patient_allergies_patient ON patient_allergies(patient_id);
CREATE INDEX idx_patient_insurance_patient ON patient_insurance(patient_id);
```

### Prescriptions, Dispensings, Claims (Relational)

```sql
CREATE TABLE prescribers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    npi             VARCHAR(10) NOT NULL,
    dea_number      VARCHAR(20),
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    suffix          VARCHAR(20),
    specialty       VARCHAR(100),
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE prescriptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    location_id     UUID NOT NULL REFERENCES pharmacy_locations(id),
    rx_number       VARCHAR(20) NOT NULL,
    patient_id      UUID NOT NULL REFERENCES patients(id),
    prescriber_id   UUID NOT NULL REFERENCES prescribers(id),
    drug_rxcui      VARCHAR(20) NOT NULL,     -- References graph drug node
    drug_ndc        VARCHAR(11),
    drug_name       VARCHAR(500) NOT NULL,
    quantity_prescribed DECIMAL(10,2) NOT NULL,
    days_supply     INTEGER NOT NULL,
    refills_authorized INTEGER NOT NULL DEFAULT 0,
    refills_remaining INTEGER NOT NULL DEFAULT 0,
    sig_text        TEXT NOT NULL,
    daw_code        VARCHAR(2) DEFAULT '0',
    origin          VARCHAR(30) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'received',
    is_controlled   BOOLEAN DEFAULT FALSE,
    dea_schedule    VARCHAR(5),
    written_date    DATE NOT NULL,
    expiration_date DATE,
    received_at     TIMESTAMPTZ DEFAULT NOW(),
    last_filled_at  TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE dispensings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    prescription_id UUID NOT NULL REFERENCES prescriptions(id),
    location_id     UUID NOT NULL REFERENCES pharmacy_locations(id),
    fill_number     INTEGER NOT NULL DEFAULT 0,
    ndc_dispensed   VARCHAR(11) NOT NULL,
    drug_rxcui      VARCHAR(20),              -- References graph drug node
    quantity_dispensed DECIMAL(10,2) NOT NULL,
    days_supply     INTEGER NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
    entered_by      UUID REFERENCES users(id),
    verified_by     UUID REFERENCES users(id),
    acquisition_cost DECIMAL(10,2),
    dispensing_fee   DECIMAL(10,2),
    patient_copay    DECIMAL(10,2),
    when_prepared    TIMESTAMPTZ,
    when_handed_over TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE claims (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dispensing_id   UUID NOT NULL REFERENCES dispensings(id),
    transaction_code VARCHAR(5) NOT NULL,
    bin_number      VARCHAR(10) NOT NULL,
    pcn             VARCHAR(20),
    ndc             VARCHAR(11) NOT NULL,
    quantity        DECIMAL(10,3) NOT NULL,
    days_supply     INTEGER NOT NULL,
    daw_code        VARCHAR(2) NOT NULL,
    date_of_service DATE NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    total_paid      DECIMAL(10,2),
    patient_pay     DECIMAL(10,2),
    reject_codes    TEXT[],
    submitted_at    TIMESTAMPTZ,
    responded_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_prescribers_npi ON prescribers(npi);
CREATE INDEX idx_rx_patient ON prescriptions(patient_id);
CREATE INDEX idx_rx_location ON prescriptions(location_id);
CREATE INDEX idx_rx_status ON prescriptions(status) WHERE status NOT IN ('dispensed', 'cancelled', 'expired');
CREATE INDEX idx_disp_rx ON dispensings(prescription_id);
CREATE INDEX idx_disp_status ON dispensings(status) WHERE status NOT IN ('picked_up', 'reversed');
CREATE INDEX idx_claims_dispensing ON claims(dispensing_id);
```

### Inventory & Controlled Substances (Relational)

```sql
CREATE TABLE inventory (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    location_id     UUID NOT NULL REFERENCES pharmacy_locations(id),
    drug_rxcui      VARCHAR(20),
    ndc             VARCHAR(11) NOT NULL,
    drug_name       VARCHAR(500),
    quantity_on_hand DECIMAL(10,2) NOT NULL DEFAULT 0,
    reorder_point   DECIMAL(10,2),
    par_level       DECIMAL(10,2),
    unit_cost       DECIMAL(10,4),
    lot_number      VARCHAR(50),
    expiration_date DATE,
    last_dispensed_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(location_id, ndc, lot_number)
);

CREATE TABLE controlled_substance_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    location_id     UUID NOT NULL REFERENCES pharmacy_locations(id),
    drug_rxcui      VARCHAR(20) NOT NULL,
    ndc             VARCHAR(11) NOT NULL,
    dea_schedule    VARCHAR(5) NOT NULL,
    action          VARCHAR(30) NOT NULL,
    quantity        DECIMAL(10,2) NOT NULL,
    balance_after   DECIMAL(10,2) NOT NULL,
    performed_by    UUID NOT NULL REFERENCES users(id),
    witnessed_by    UUID REFERENCES users(id),
    prescription_id UUID REFERENCES prescriptions(id),
    dispensing_id   UUID REFERENCES dispensings(id),
    pdmp_reported   BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_inv_location_ndc ON inventory(location_id, ndc);
CREATE INDEX idx_cs_log_location ON controlled_substance_log(location_id, created_at);
```

### Audit Log (Relational)

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    user_id         UUID,
    action          VARCHAR(50) NOT NULL,
    resource_type   VARCHAR(50) NOT NULL,
    resource_id     UUID,
    ip_address      INET,
    details         JSONB,
    phi_accessed    BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_audit_user ON audit_log(user_id, created_at);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id);
```

---

## Graph Layer (Knowledge & Relationship Network)

```sql
-- ============================================================
-- PROPERTY GRAPH: Nodes
-- ============================================================
CREATE TABLE graph_nodes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    node_type       VARCHAR(50) NOT NULL,
    -- Node types:
    -- 'drug'         - A clinical drug concept (RxNorm)
    -- 'ingredient'   - An active ingredient
    -- 'drug_class'   - Therapeutic class (ATC, AHFS)
    -- 'disease'      - ICD-10 condition
    -- 'gene'         - Pharmacogenomic gene
    -- 'patient'      - Patient entity (references relational patients table)
    -- 'prescriber'   - Prescriber entity (references relational prescribers table)
    -- 'pharmacy'     - Pharmacy location
    -- 'side_effect'  - Adverse effect
    -- 'pathway'      - Metabolic or pharmacokinetic pathway (CYP enzymes)
    external_id     VARCHAR(50),              -- RxCUI, ATC code, ICD-10, NPI, etc.
    external_system VARCHAR(30),              -- 'rxnorm', 'atc', 'icd10', 'drugbank', 'npi'
    name            VARCHAR(500) NOT NULL,
    properties      JSONB NOT NULL DEFAULT '{}',
    -- properties example (drug node):
    -- {
    --   "rxcui": "197361",
    --   "brand_name": "Zestril",
    --   "strength": "10 mg",
    --   "dose_form": "Oral Tablet",
    --   "dea_schedule": null,
    --   "ndc_codes": ["00093071001", "00093071005"],
    --   "half_life_hours": 12,
    --   "metabolism": ["CYP2D6", "CYP3A4"]
    -- }
    -- properties example (patient node):
    -- {
    --   "patient_table_id": "uuid-from-patients-table",
    --   "age": 65,
    --   "weight_kg": 82,
    --   "renal_function_egfr": 68,
    --   "active_medication_count": 8
    -- }
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_gn_type ON graph_nodes(node_type);
CREATE INDEX idx_gn_external ON graph_nodes(external_system, external_id);
CREATE INDEX idx_gn_name ON graph_nodes USING GIN (to_tsvector('english', name));
CREATE INDEX idx_gn_properties ON graph_nodes USING GIN (properties jsonb_path_ops);

-- ============================================================
-- PROPERTY GRAPH: Edges
-- ============================================================
CREATE TABLE graph_edges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_id       UUID NOT NULL REFERENCES graph_nodes(id),
    target_id       UUID NOT NULL REFERENCES graph_nodes(id),
    edge_type       VARCHAR(50) NOT NULL,
    -- Edge types:
    -- Drug relationships:
    --   'interacts_with'    - Drug-drug interaction
    --   'contains'          - Drug contains ingredient
    --   'belongs_to_class'  - Drug belongs to therapeutic class
    --   'treats'            - Drug treats disease/condition
    --   'contraindicated_for' - Drug contraindicated for condition
    --   'metabolized_by'    - Drug metabolized by enzyme/pathway
    --   'brand_of'          - Brand drug is a brand of generic
    --   'causes_side_effect' - Drug causes adverse effect
    -- Clinical relationships:
    --   'prescribed_to'     - Prescriber prescribed to patient (temporal)
    --   'currently_taking'  - Patient currently taking drug
    --   'allergic_to'       - Patient allergic to drug/ingredient/class
    --   'diagnosed_with'    - Patient diagnosed with condition
    --   'dispensed_at'      - Patient dispensed at pharmacy
    -- Network relationships:
    --   'prescribes_to'     - Prescriber-pharmacy dispensing relationship
    --   'refers_to'         - Prescriber refers patients to another prescriber
    properties      JSONB NOT NULL DEFAULT '{}',
    -- properties example (interacts_with):
    -- {
    --   "severity": "major",
    --   "evidence_level": "established",
    --   "clinical_effect": "Increased risk of hyperkalemia",
    --   "management": "Monitor serum potassium; consider alternative",
    --   "source": "drugbank",
    --   "source_id": "DB00542-DB01050",
    --   "references": ["PMID:12345678"],
    --   "ai_predicted": false,
    --   "ai_confidence": null
    -- }
    -- properties example (currently_taking):
    -- {
    --   "prescription_id": "uuid-...",
    --   "start_date": "2026-01-15",
    --   "dose": "10 mg daily",
    --   "adherence_score": 0.85,
    --   "last_fill_date": "2026-04-15"
    -- }
    -- properties example (prescribed_to — temporal):
    -- {
    --   "first_prescription_date": "2025-03-01",
    --   "last_prescription_date": "2026-05-19",
    --   "total_prescriptions": 12,
    --   "controlled_substance_count": 2
    -- }
    weight          DECIMAL(10,4),            -- Edge weight for graph algorithms
    valid_from      TIMESTAMPTZ,              -- Temporal validity start
    valid_to        TIMESTAMPTZ,              -- Temporal validity end (NULL = current)
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_ge_source ON graph_edges(source_id, edge_type);
CREATE INDEX idx_ge_target ON graph_edges(target_id, edge_type);
CREATE INDEX idx_ge_type ON graph_edges(edge_type);
CREATE INDEX idx_ge_active ON graph_edges(edge_type) WHERE is_active = TRUE;
CREATE INDEX idx_ge_properties ON graph_edges USING GIN (properties jsonb_path_ops);
-- Composite index for interaction lookups
CREATE INDEX idx_ge_interaction ON graph_edges(source_id, target_id)
    WHERE edge_type = 'interacts_with' AND is_active = TRUE;
```

## Graph Sync Tracking

```sql
-- Tracks synchronization between relational tables and graph nodes
CREATE TABLE graph_sync_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_table    VARCHAR(50) NOT NULL,     -- 'patients', 'prescriptions', 'dispensings'
    source_id       UUID NOT NULL,
    graph_node_id   UUID REFERENCES graph_nodes(id),
    sync_type       VARCHAR(20) NOT NULL,     -- 'create', 'update', 'delete'
    synced_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_sync_source ON graph_sync_log(source_table, source_id);
```

---

## Example Graph Queries

### Check all drug interactions for a patient's current medications

```sql
-- Using recursive CTE on PostgreSQL adjacency tables
WITH patient_drugs AS (
    -- Get all drugs the patient is currently taking
    SELECT ge.target_id AS drug_node_id, gn.name AS drug_name, gn.external_id AS rxcui
    FROM graph_edges ge
    JOIN graph_nodes gn ON gn.id = ge.target_id
    WHERE ge.source_id = (
        SELECT id FROM graph_nodes
        WHERE node_type = 'patient' AND properties->>'patient_table_id' = 'patient-uuid-here'
    )
    AND ge.edge_type = 'currently_taking'
    AND ge.is_active = TRUE
)
SELECT
    d1.drug_name AS drug_a,
    d2.drug_name AS drug_b,
    ge.properties->>'severity' AS severity,
    ge.properties->>'clinical_effect' AS clinical_effect,
    ge.properties->>'management' AS management,
    (ge.properties->>'ai_predicted')::boolean AS ai_predicted
FROM patient_drugs d1
JOIN graph_edges ge ON ge.source_id = d1.drug_node_id
    AND ge.edge_type = 'interacts_with'
    AND ge.is_active = TRUE
JOIN patient_drugs d2 ON d2.drug_node_id = ge.target_id
WHERE d1.drug_node_id < d2.drug_node_id  -- Avoid duplicate pairs
ORDER BY
    CASE ge.properties->>'severity'
        WHEN 'contraindicated' THEN 1
        WHEN 'major' THEN 2
        WHEN 'moderate' THEN 3
        WHEN 'minor' THEN 4
    END;
```

### Find all drugs that interact with a new prescription via shared metabolic pathway

```sql
-- Multi-hop traversal: Drug → metabolized_by → Pathway ← metabolized_by ← Patient's other drugs
WITH new_drug_pathways AS (
    SELECT ge.target_id AS pathway_id, gn.name AS pathway_name
    FROM graph_edges ge
    JOIN graph_nodes gn ON gn.id = ge.target_id
    WHERE ge.source_id = (SELECT id FROM graph_nodes WHERE external_id = '197361' AND external_system = 'rxnorm')
    AND ge.edge_type = 'metabolized_by'
),
patient_drugs AS (
    SELECT ge.target_id AS drug_node_id
    FROM graph_edges ge
    WHERE ge.source_id = (SELECT id FROM graph_nodes WHERE properties->>'patient_table_id' = 'patient-uuid')
    AND ge.edge_type = 'currently_taking'
    AND ge.is_active = TRUE
),
competing_drugs AS (
    SELECT DISTINCT gn.name AS drug_name, ndp.pathway_name,
           ge.properties->>'inhibition_type' AS inhibition_type
    FROM patient_drugs pd
    JOIN graph_edges ge ON ge.source_id = pd.drug_node_id AND ge.edge_type = 'metabolized_by'
    JOIN new_drug_pathways ndp ON ndp.pathway_id = ge.target_id
    JOIN graph_nodes gn ON gn.id = pd.drug_node_id
)
SELECT * FROM competing_drugs;
```

### Prescriber network analysis for controlled substance diversion detection

```sql
-- Find prescribers with unusually high controlled substance ratios
-- directed to a specific pharmacy
WITH prescriber_stats AS (
    SELECT
        ge.source_id AS prescriber_node_id,
        gn.name AS prescriber_name,
        gn.external_id AS prescriber_npi,
        (ge.properties->>'total_prescriptions')::int AS total_rx,
        (ge.properties->>'controlled_substance_count')::int AS cs_count,
        CASE WHEN (ge.properties->>'total_prescriptions')::int > 0
            THEN (ge.properties->>'controlled_substance_count')::numeric /
                 (ge.properties->>'total_prescriptions')::numeric
            ELSE 0 END AS cs_ratio
    FROM graph_edges ge
    JOIN graph_nodes gn ON gn.id = ge.source_id
    WHERE ge.edge_type = 'prescribes_to'
      AND ge.target_id = (SELECT id FROM graph_nodes WHERE node_type = 'pharmacy' AND external_id = 'NCPDP-123456')
      AND ge.is_active = TRUE
)
SELECT *
FROM prescriber_stats
WHERE cs_ratio > 0.5  -- More than 50% controlled substances
  AND total_rx >= 10   -- Minimum sample size
ORDER BY cs_ratio DESC;
```

### Therapeutic alternative suggestion via class traversal

```sql
-- Patient can't take Drug X (allergy). Find alternatives in the same therapeutic class.
WITH target_classes AS (
    -- Get the therapeutic classes of the original drug
    SELECT ge.target_id AS class_id
    FROM graph_edges ge
    WHERE ge.source_id = (SELECT id FROM graph_nodes WHERE external_id = '197361' AND external_system = 'rxnorm')
    AND ge.edge_type = 'belongs_to_class'
),
alternatives AS (
    -- Find other drugs in those classes
    SELECT DISTINCT gn.id, gn.name, gn.external_id AS rxcui, gn.properties
    FROM target_classes tc
    JOIN graph_edges ge ON ge.target_id = tc.class_id AND ge.edge_type = 'belongs_to_class'
    JOIN graph_nodes gn ON gn.id = ge.source_id AND gn.node_type = 'drug'
    WHERE gn.external_id != '197361'  -- Exclude the original drug
    AND gn.is_active = TRUE
),
-- Filter out drugs the patient is allergic to
safe_alternatives AS (
    SELECT a.*
    FROM alternatives a
    WHERE NOT EXISTS (
        SELECT 1 FROM graph_edges ge
        WHERE ge.source_id = (SELECT id FROM graph_nodes WHERE properties->>'patient_table_id' = 'patient-uuid')
        AND ge.edge_type = 'allergic_to'
        AND (ge.target_id = a.id
             OR ge.target_id IN (
                 SELECT ge2.target_id FROM graph_edges ge2
                 WHERE ge2.source_id = a.id AND ge2.edge_type = 'contains'
             ))
    )
)
SELECT name, rxcui, properties->>'strength' AS strength, properties->>'dose_form' AS dose_form
FROM safe_alternatives
ORDER BY name;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organization & Users | 3 | organizations, pharmacy_locations, users |
| Patients | 3 | patients, patient_allergies, patient_insurance |
| Prescribers | 1 | prescribers |
| Prescription & Dispensing | 2 | prescriptions, dispensings |
| Claims | 1 | claims |
| Inventory & Controlled Substances | 2 | inventory, controlled_substance_log |
| Audit | 1 | audit_log |
| Graph Layer | 3 | graph_nodes, graph_edges, graph_sync_log |
| **Total** | **16** | Plus a rich knowledge graph inside graph_nodes/graph_edges |

---

## Key Design Decisions

1. **Two complementary data models, not two competing ones** — the relational tables own all operational/transactional data (prescriptions, dispensings, claims, inventory). The graph layer owns relationship and knowledge data (interactions, therapeutic classes, patient medication networks). Neither duplicates the other's primary responsibility.

2. **Graph modeled in PostgreSQL** — using `graph_nodes` / `graph_edges` adjacency tables keeps the deployment to a single database engine. For teams needing deeper graph capabilities (>5-hop traversals, graph algorithms at scale), the same schema maps directly to Neo4j with minimal refactoring.

3. **External ID system for graph nodes** — every graph node carries `external_id` and `external_system` fields. Drug nodes reference RxNorm CUIs, disease nodes reference ICD-10 codes, prescribers reference NPIs. This enables loading data from multiple knowledge sources (DrugBank, RxNorm, FDA) into the same graph.

4. **Drug interaction edges carry rich metadata** — severity, evidence level, clinical effect, management guidance, source attribution, and AI prediction confidence are all edge properties. This allows the DUR system to present clinically meaningful alerts rather than just "interaction detected."

5. **Temporal graph edges** — `valid_from` / `valid_to` fields on edges enable temporal queries: "What was this patient taking in March 2026?" and "When did this prescriber start sending controlled substance prescriptions to this pharmacy?" This is critical for DEA audit support and diversion investigation.

6. **Patient nodes mirror relational patient records** — graph patient nodes store a reference to the relational `patients.id` plus computed properties (age, medication count, adherence score) useful for graph queries. The relational table is the source of truth; the graph node is a projection.

7. **Graph sync log for consistency** — the `graph_sync_log` table tracks when relational data was last synchronized to graph nodes. This enables background workers to detect and repair sync drift, and provides auditability of the graph update process.

8. **Prescriber-pharmacy relationship edges for network analysis** — edges between prescriber and pharmacy nodes aggregate prescription volume and controlled substance counts. This enables automated detection of suspicious prescribing patterns (e.g., a prescriber sending 80% controlled substance prescriptions to a single pharmacy from outside the area).

9. **Metabolic pathway nodes for CYP-mediated interaction detection** — CYP enzyme nodes (CYP2D6, CYP3A4, etc.) in the graph enable multi-hop interaction queries: "If patient is taking a CYP3A4 inhibitor, which of their other medications are CYP3A4 substrates?" This catches pharmacokinetic interactions that simple drug-pair lookups miss.

10. **Graph neural network readiness** — the `graph_nodes` / `graph_edges` structure maps directly to GNN training data formats. Drug node properties become node feature vectors, interaction edges become training labels, and the graph structure provides the message-passing topology. This enables the AI-native DDI prediction capability described in the project research.
