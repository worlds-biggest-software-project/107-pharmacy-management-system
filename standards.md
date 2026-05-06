# Standards & API Reference

> Project: Pharmacy Management System · Generated: 2026-05-06

## Industry Standards & Specifications

### ISO Standards

**ISO 17523:2025 — Health Informatics: Requirements for Electronic Prescriptions**
- URL: https://www.iso.org/standard/86438.html
- Specifies the data elements required for electronic prescriptions (ePrescriptions) across jurisdictions and clinical settings (primary care, hospital, LTC). Defines what constitutes a legally valid e-prescription information object issued by a prescribing professional and received by a dispensing professional. This is the foundational standard for prescription data models in a pharmacy management system.

**ISO 11616:2017 — Health Informatics: Identification of Medicinal Products (IDMP)**
- URL: https://www.iso.org/standard/70044.html
- Defines data elements and structures for the unique global identification and exchange of regulated pharmaceutical product information. Enables unambiguous identification of medicinal products at multiple levels of specificity (ingredient, product, pack). Relevant for drug master data management, formulary construction, and interoperability with regulatory databases and EHRs.

**ISO 27799:2016 — Health Informatics: Information Security Management in Health Using ISO/IEC 27002**
- URL: https://www.iso.org/standard/62777.html
- Provides guidance on information security controls for health informatics systems, including pharmacy systems that handle Protected Health Information (PHI). Applicable to risk assessments, access control policies, and audit logging requirements.

### W3C & IETF Standards

**RFC 7519 — JSON Web Token (JWT)**
- URL: https://datatracker.ietf.org/doc/html/rfc7519
- JWT is the token format used by SMART on FHIR and OAuth 2.0 flows. Pharmacy system APIs and integrations with EHRs, PBMs, and prescriber networks use JWTs for stateless, secure authentication and authorization.

**RFC 6749 — The OAuth 2.0 Authorization Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- The foundation for SMART on FHIR authentication. Pharmacy management systems that expose FHIR APIs or integrate with external systems (payers, prescribers, EHRs) must implement OAuth 2.0 authorization flows.

**RFC 7231 — HTTP/1.1: Semantics and Content**
- URL: https://datatracker.ietf.org/doc/html/rfc7231
- Governs the HTTP semantics underpinning all REST APIs used in pharmacy system integrations (FHIR endpoints, NCPDP switch APIs, drug information APIs).

**W3C WCAG 2.1 — Web Content Accessibility Guidelines**
- URL: https://www.w3.org/TR/WCAG21/
- Applies to web-based pharmacy management UIs, patient portals, and refill request interfaces. Level AA compliance is the standard expectation for healthcare software.

### Data Model & API Specifications

**HL7 FHIR R4 / R5 — Fast Healthcare Interoperability Resources**
- URL: https://www.hl7.org/fhir/
- The dominant modern standard for healthcare data exchange. FHIR defines the core pharmacy resources: `Medication`, `MedicationRequest`, `MedicationDispense`, `MedicationAdministration`, and `MedicationStatement`. Any pharmacy management system targeting EHR integration, payer connectivity, or patient-facing apps must support FHIR R4 as a minimum.

**HL7 US Core Implementation Guide (v8.0.0 / v9.0.0)**
- URL: https://hl7.org/fhir/us/core/
- US-specific FHIR profile set that defines mandatory data elements for medication lists, patient demographics, and clinical data. Baseline requirement for ONC certification and Surescripts connectivity.

**HL7 FHIR Specialty Rx Implementation Guide**
- URL: https://build.fhir.org/ig/HL7/fhir-specialty-rx/
- Joint HL7/NCPDP guide describing the exchange of patient demographic, clinical, consent, and coverage data to support specialty medication fulfillment and patient enrollment in manufacturer support programs.

**HL7 / NCPDP Pharmacist eCare Plan (PeCP)**
- URL: https://www.ncpdp.org/NCPDP/media/pdf/ExecutiveSummary_PeCP.pdf
- Uses HL7 CDA and FHIR standards to document comprehensive medication therapy management (MTM) activities. Relevant for pharmacy management systems supporting clinical services and pharmacist-documented care plans.

**US PDMP FHIR Implementation Guide**
- URL: https://build.fhir.org/ig/HL7/fhir-pdmp/
- Maps FHIR resources to Prescription Drug Monitoring Program (PDMP) data requirements. Pharmacy management systems must query and report to state PDMP registries for controlled substance dispensing.

**NCPDP SCRIPT Standard (v2017071 / v2023011)**
- URL: https://www.ncpdp.org/Resources/ePrescribing-Industry-Information
- The national XML/EDI standard for electronic prescribing in the US. Defines transaction types including new prescriptions (NEWRX), refill requests (REFREQ), cancellations (CANRX), prescription fill status (RXFILL), and medication history requests (RXHREQ). Mandated under HIPAA; required for Medicare Part D participation. The 2023 version adds structured and codified SIG, specialty medication workflows, and enhanced prior authorization transactions.

**NCPDP Telecommunication Standard Version D.0 (migrating to Version F6 by 2028)**
- URL: https://standards.ncpdp.org/Access-to-Standards.aspx
- The core EDI standard for real-time pharmacy claims adjudication with pharmacy benefit managers (PBMs) and insurers. All retail pharmacy claims in the US are transmitted using this format. Pharmacies must migrate from D.0 to Version F6 by February 11, 2028 per updated HIPAA final rule.

**NCPDP Formulary & Benefit (F&B) Standard**
- URL: https://www.ncpdp.org/resources.aspx
- Defines the data format for plan formulary information exchanged between PBMs and prescribers/pharmacies. Used for drug coverage lookups and real-time prescription benefit (RTPB) checks at the point of prescribing.

**NCPDP Real-Time Prescription Benefit (RTPB) Standard**
- URL: https://www.ncpdp.org/resources.aspx
- Enables real-time lookups of patient-specific drug costs, formulary tier, and alternative medications at the point of care. Becoming increasingly required for payer connectivity as CMS mandates expand.

**OpenAPI Specification 3.1 (OAS)**
- URL: https://spec.openapis.org/oas/v3.1.0
- The standard format for documenting REST APIs. Pharmacy system integration APIs (including PioneerRx Enterprise API and Surescripts partner APIs) should publish OAS 3.1 definitions for partner developers.

**RxNorm Normalized Drug Nomenclature**
- URL: https://www.nlm.nih.gov/research/umls/rxnorm/index.html
- NLM's standardized naming system for clinical drugs. RxNorm concept unique identifiers (RxCUI) are the lingua franca for linking prescriptions, dispensing records, drug interaction databases, and formularies across disparate systems. A pharmacy management system must map all drug products to RxNorm codes.

**GS1 DataMatrix / GS1-128 Barcoding Standards**
- URL: https://www.gs1.org/industries/healthcare/standards
- GS1 identifiers (GTIN for products, GLN for locations, SSCC for shipments) are mandated by DSCSA for drug serialization and track-and-trace. Pharmacy systems must read and process GS1-encoded barcodes to verify product authenticity at receiving and dispensing.

### Security & Authentication Standards

**SMART on FHIR v2.2.0 (EHR Launch & Standalone Launch)**
- URL: https://smarthealthit.org/smart-on-fhir/
- The standard framework for third-party app authorization against FHIR servers. Pharmacy management systems exposing FHIR APIs to prescribers, patients, or care team apps must implement SMART on FHIR launch protocols with OAuth 2.0 and OpenID Connect.

**OpenID Connect 1.0 (OIDC)**
- URL: https://openid.net/connect/
- Identity layer on top of OAuth 2.0 used for user authentication in pharmacy software. Required for SMART on FHIR implementations; supports single sign-on (SSO) across integrated systems.

**HIPAA Security Rule (45 CFR Part 164, Subparts A & C)**
- URL: https://www.hhs.gov/hipaa/for-professionals/security/index.html
- Mandates administrative, physical, and technical safeguards for electronic PHI. Pharmacy systems must implement access controls, audit logging, encryption (AES-256 at rest, TLS 1.3 in transit), and breach notification capabilities.

**DEA 21 CFR Part 1311 — Electronic Prescriptions for Controlled Substances (EPCS)**
- URL: https://www.ecfr.gov/current/title-21/chapter-II/part-1311
- DEA regulations specifying identity proofing, two-factor authentication (2FA), and audit requirements for electronically prescribing and dispensing Schedule II–V controlled substances. Pharmacy systems must implement compliant EPCS workflows.

**NIST SP 800-63B — Digital Identity Guidelines: Authentication**
- URL: https://pages.nist.gov/800-63-3/sp800-63b.html
- NIST guidelines for authenticator assurance levels (AAL1–AAL3). Pharmacy software handling controlled substances and PHI should target AAL2 minimum (multifactor authentication).

**OWASP Application Security Verification Standard (ASVS) v4.0**
- URL: https://owasp.org/www-project-application-security-verification-standard/
- Framework for security requirements in web application development. Relevant to pharmacy system web portals, patient-facing refill apps, and API endpoints.

### MCP Server Specifications

**Model Context Protocol (MCP) — Anthropic / Open Standard**
- URL: https://modelcontextprotocol.io/specification/2025-11-25
- GitHub: https://github.com/modelcontextprotocol
- MCP standardizes how AI agents connect to external data sources and tools. Pharmacy management systems can expose MCP servers to enable AI agents (clinical decision support, medication therapy management bots, prior authorization automation) to query patient records, drug databases, formularies, and dispensing history without bespoke integrations. MCP has been identified as having strong applicability in pharmaceutical and healthcare agentic AI workflows.

### Regulatory Compliance Frameworks

**Drug Supply Chain Security Act (DSCSA)**
- URL: https://www.fda.gov/drugs/drug-supply-chain-integrity/drug-supply-chain-security-act-dscsa
- FDA regulation requiring electronic, interoperable track-and-trace of prescription drugs at the package level from manufacturer to dispenser. Full enforcement for large pharmacies was November 2025; small dispensers (≤25 licensed pharmacists) have until November 27, 2026. Uses GS1 identifiers (GTIN + serial number) and mandates verification of product authenticity at receiving.

**CMS Interoperability Standards and Prior Authorization for Drugs (Proposed Rule, April 2026)**
- URL: https://www.federalregister.gov/documents/2026/04/14/2026-07205/
- Proposed CMS rule mandating that Medicaid, CHIP, and QHP issuers support NCPDP SCRIPT for electronic prior authorization of pharmacy-benefit drugs, and HL7 FHIR Da Vinci PAS IG for medical-benefit drugs. Compliance deadline: October 1, 2027.

---

## Similar Products — Developer Documentation & APIs

### PioneerRx (RedSail Technologies)

- **Description:** The most widely adopted pharmacy management platform for US independent community pharmacies. Offers end-to-end dispensing, POS, inventory, clinical services, and patient engagement.
- **API Documentation:** https://support.pioneerrx.com/apidoc/
- **Available APIs:**
  - Enterprise API — patient data retrieval, prescription details, MTM actions (https://support.pioneerrx.com/apidoc/PioneerRxEnterpriseAPI/)
  - Rx Event API — real-time event stream of prescription lifecycle events via HTTPS web services (https://support.pioneerrx.com/apidoc/RxEvents/)
  - Patient Data Exchange API — patient matching and cross-system data exchange (https://support.pioneerrx.com/apidoc/PatientDataExchangeAPI/)
- **SDKs/Libraries:** None publicly listed; REST/HTTPS-based
- **Developer Guide:** Contact PioneerRxDataPrograms@PioneerRx.com for partner access
- **Standards:** REST/JSON; NCPDP SCRIPT for ePrescribing connectivity
- **Authentication:** HTTPS; partner credentialing required

### Surescripts

- **Description:** The national health information network connecting over 2 million healthcare professionals, 67,000 pharmacies, and most US health plans. Provides ePrescribing, medication history, real-time prescription benefits, and electronic prior authorization.
- **API Documentation:** https://surescripts.com/ (partner access required; see integration guides at https://osplabssolutions.hashnode.dev/a-complete-guide-to-surescripts-api-systems-and-integration-services)
- **Key API Services:**
  - NewRx — electronic transmission of new prescriptions (NCPDP SCRIPT NEWRX)
  - Real-Time Prescription Benefit (RTPB) — patient-specific cost and formulary checks
  - Medication History — 13 months of dispensed medication history
  - Electronic Prior Authorization (ePA) — streamlines PA workflows
  - E-Prescribing for Controlled Substances (EPCS) — DEA-compliant EPCS
- **SDKs/Libraries:** None public; integration via certified EHR/pharmacy system vendors
- **Developer Guide:** Partner certification required; must submit questionnaire and pass Surescripts network review
- **Standards:** NCPDP SCRIPT v2017071 / v2023011; HL7 FHIR for RTPB and ePA
- **Authentication:** Certificate-based mutual TLS; API key for partner integrations

### DoseSpot

- **Description:** Embedded ePrescribing platform for EHR and health IT vendors. Provides a white-label prescribing UI and API that connects to the Surescripts network.
- **API Documentation:** https://dosespot.com/full-integration/ and https://dosespot.com/eprescribing-integration-overview/
- **Available APIs:**
  - Full Integration: 250+ API calls covering patient, prescriber, prescription, and pharmacy data
  - JumpStart Integration: 70+ API calls for lightweight integrations
  - Total DoseSpot Solution: 140+ endpoints
- **SDKs/Libraries:** Client documentation, integration test tool; contact DoseSpot for SDK access
- **Developer Guide:** https://dosespot.com/4-steps-to-get-your-ehr-software-integrations-clinician-ready/
- **Standards:** NCPDP SCRIPT (Surescripts certified); REST/JSON
- **Authentication:** OAuth 2.0; API key per integration

### RxNorm API — National Library of Medicine (NLM)

- **Description:** Free, open REST API providing normalized drug names, RxCUI identifiers, NDC codes, drug relationships, and links to major drug vocabularies (First Databank, Micromedex, Multum, Gold Standard). The canonical drug nomenclature standard in US pharmacy systems.
- **API Documentation:** https://lhncbc.nlm.nih.gov/RxNav/APIs/RxNormAPIs.html
- **Key Endpoints:**
  - `findRxcuiByString` — look up RxCUI by drug name
  - `findRxcuiById` — retrieve concepts by external identifier (NDC, NDA, etc.)
  - `getNDCs` — get all NDCs for a concept
  - `getAllRelatedInfo` — retrieve related concepts (ingredients, brands, packs)
  - `getApproximateMatch` — fuzzy name search
  - `getDrugs` — get drugs containing a specific ingredient
- **SDKs/Libraries:** Community R package (`npi`); no official SDK
- **Developer Guide:** https://lhncbc.nlm.nih.gov/RxNav/APIs/index.html
- **Standards:** REST/JSON and REST/XML
- **Authentication:** None required; rate limit 20 requests/second; completely free and open

### openFDA Drug API — U.S. Food and Drug Administration

- **Description:** Public FDA drug data API covering adverse events, product labeling, NDC directory, recall enforcement reports, drug approvals (Drugs@FDA), and drug shortages. Returns JSON; built on Elasticsearch.
- **API Documentation:** https://open.fda.gov/apis/drug/
- **Key Endpoints:**
  - `/drug/event.json` — FAERS adverse event reports
  - `/drug/label.json` — structured product labeling (prescribing information)
  - `/drug/ndc.json` — National Drug Code directory
  - `/drug/enforcement.json` — recall enforcement reports
  - `/drug/drugsfda.json` — drug approvals since 1939
  - `/drug/drugshortages.json` — current and historical drug shortages
- **SDKs/Libraries:** Community R package (`openFDA`); Microsoft Power Platform connector
- **Developer Guide:** https://open.fda.gov/apis/
- **Standards:** REST/JSON; OpenAPI-compatible
- **Authentication:** API key optional (higher rate limits with key); free and public

### DrugBank API

- **Description:** Comprehensive pharmaceutical knowledge base providing drug information, drug-drug interactions (DDI), drug-food interactions, drug-disease contraindications, pharmacokinetics, and drug product data. Commercial service widely used for clinical decision support integration.
- **API Documentation:** https://docs.drugbank.com/ and https://dev.drugbank.com/guides/api
- **Key Capabilities:**
  - Drug-Drug Interaction (DDI) Checker — checks interactions between up to 40 drugs simultaneously; returns severity (minor/moderate/major) and evidence strength
  - Drug product lookup by NDC, RxNorm, or DrugBank ID
  - Ingredient and product identification
  - Pharmacokinetics and pharmacodynamics data
- **SDKs/Libraries:** REST/JSON API; no official SDK (contact DrugBank for integration support)
- **Developer Guide:** https://dev.drugbank.com/guides/implementation/ddi_checker
- **Standards:** REST/JSON; OAuth 2.0 / API key authentication
- **Authentication:** API key (obtained from DrugBank account dashboard)
- **Pricing:** Commercial licensing; contact DrugBank for pricing

### NPPES NPI Registry API — CMS / HHS

- **Description:** Public REST API for the National Plan and Provider Enumeration System (NPPES). Enables lookup of National Provider Identifiers (NPIs) for individual prescribers and organizations. Essential for pharmacy systems to validate prescriber credentials and route prescriptions.
- **API Documentation:** https://npiregistry.cms.hhs.gov/api-page
- **Base URL:** `https://npiregistry.cms.hhs.gov/api/`
- **Key Parameters:** `number` (NPI), `enumeration_type`, `first_name`, `last_name`, `organization_name`, `city`, `state`, `postal_code`
- **SDKs/Libraries:** Community R package (`npi`); community npm package for Node.js
- **Developer Guide:** https://npiregistry.cms.hhs.gov/demo-api
- **Standards:** REST/JSON
- **Authentication:** None; completely open and free

### OpenEMR FHIR API

- **Description:** Open-source EHR with a comprehensive FHIR R4 API. Relevant as an integration target for pharmacy systems connecting to open-source EHR deployments. SMART on FHIR v2.2.0 compliant; US Core 8.0 compliant.
- **API Documentation:** https://github.com/openemr/openemr/blob/master/Documentation/api/FHIR_API.md
- **FHIR Resources Supported:** MedicationRequest, MedicationStatement, Patient, Practitioner, Organization, Coverage, and many others
- **SDKs/Libraries:** Standard FHIR client libraries (HAPI FHIR for Java, fhirclient for Python/JS)
- **Developer Guide:** https://github.com/openemr/openemr/blob/master/FHIR_README.md
- **Standards:** HL7 FHIR R4; SMART on FHIR v2.2.0; US Core 8.0
- **Authentication:** OAuth 2.0 (SMART on FHIR); API key for internal API

### Starlight API — NCPDP D.0 JSON REST API

- **Description:** Third-party API that wraps the NCPDP D.0 Telecommunication Standard in a modern JSON REST interface. Developers submit patient, insurance, and prescription data as JSON; Starlight handles NCPDP encoding, switch routing, and payer sheet management; returns clean JSON with adjudication results.
- **API Documentation:** https://starlightapi.com/blog/pharmacy-claims-processing-workflow
- **Use Case:** Enables pharmacy management systems to submit claims to PBMs without implementing raw NCPDP D.0 EDI parsing
- **Standards:** Wraps NCPDP Telecommunication Standard D.0; REST/JSON external interface
- **Authentication:** API key

---

## Notes

### Gaps and Evolving Areas

- **NCPDP Version F6 migration**: Pharmacies must transition from D.0 to Version F6 by February 11, 2028. Documentation on Version F6 specifics is currently available only to NCPDP members. Pharmacy management systems built today should architect their claims engine for this transition.

- **CMS Prior Authorization mandate (2027)**: The April 2026 proposed rule, if finalized, will require payer support for NCPDP SCRIPT ePA and HL7 FHIR Da Vinci PAS by October 1, 2027. Systems should implement both pathways.

- **DSCSA interoperability for small pharmacies**: Small dispensers (≤25 pharmacists) have until November 27, 2026 to achieve full DSCSA electronic interoperability. Pharmacy management systems targeting independent pharmacies should prioritize DSCSA compliance tooling.

- **MCP server opportunity**: No major pharmacy management system currently publishes an MCP server. This represents a significant differentiator for an AI-native pharmacy platform — exposing patient medication history, formulary, and dispensing APIs as MCP tools would enable AI agents to perform prior authorization, clinical decision support, and adherence outreach natively.

- **Surescripts partner access**: Surescripts integration requires vendor certification and is not openly accessible. New pharmacy systems should plan for a 3–6 month Surescripts certification process before go-live.

- **IDMP (ISO 11616) adoption**: The European Medicines Agency (EMA) mandates IDMP for regulatory submissions in the EU. US adoption is voluntary but growing, particularly for global pharmaceutical companies. This may become relevant for pharmacy systems serving specialty or international markets.
