# Pharmacy Management System -- Phased Development Plan

> Project: Pharmacy Management System (Candidate #107)
> Created: 2026-05-25
> Status: Planning

---

## Technology Decisions

### Primary Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Backend Runtime** | Node.js 22 LTS (TypeScript) | Strong FHIR library ecosystem (fhirclient), async I/O suited to high-volume message processing (NCPDP SCRIPT, claims adjudication), large talent pool. TypeScript provides type safety critical for healthcare data. |
| **API Framework** | NestJS | Modular architecture maps naturally to bounded contexts (dispensing, claims, inventory, clinical services). Built-in dependency injection, OpenAPI generation, and guard-based RBAC support. |
| **Primary Database** | PostgreSQL 16+ | JSONB support for payer-specific and jurisdiction-specific variability (Hybrid model, Data Model Suggestion 3). Row-Level Security for multi-tenant isolation. Partitioning for audit logs. GIN indexes for JSONB containment queries on allergies, insurance, and drug data. Mature HIPAA-compliant deployment patterns. |
| **Data Model** | Hybrid Relational + JSONB (Suggestion 3) with Graph Extension (Suggestion 4) | The hybrid model provides the best balance: relational integrity for core workflows (prescriptions, dispensings, claims, controlled substances), JSONB flexibility for state-specific regulations, payer-specific claim fields, and clinical service documentation. The graph extension (graph_nodes/graph_edges in PostgreSQL) powers the AI-native drug interaction network, therapeutic class traversal, and prescriber-pharmacy relationship analysis. 15 relational tables + 3 graph tables = 18 total. |
| **Caching** | Redis 7+ | Session management, dispensing queue state, real-time benefit check caching, rate limiting for external API calls (RxNorm, openFDA). |
| **Message Queue** | NATS JetStream | Lightweight, high-performance message broker for async workflows: claim submission/response, PDMP reporting, immunization registry reporting, AI prediction pipelines. Supports exactly-once delivery for claim processing. |
| **Search** | PostgreSQL full-text search (initial); Elasticsearch (Phase 7+) | Drug name search, patient lookup, and prescriber search start with PostgreSQL GIN/tsvector indexes. Elasticsearch added when analytics and log aggregation scale demands it. |
| **Frontend** | React 19 + Next.js 15 (App Router) | Server components for pharmacist dashboard, dispensing queue, and verification workflow. React Server Actions for form submissions. Tailwind CSS + shadcn/ui for accessible, keyboard-navigable interfaces (WCAG 2.1 AA). |
| **AI/ML** | Python microservices (FastAPI) | DDI prediction (graph neural networks via PyTorch Geometric), adherence risk scoring (scikit-learn / XGBoost), inventory demand forecasting (Prophet / temporal fusion transformer). Communicates with main backend via NATS and REST. |
| **FHIR** | HAPI FHIR (Java, Apache 2.0) as sidecar, or fhir.js client library | HAPI FHIR provides validated FHIR R4 resource parsing, US Core profile conformance, and SMART on FHIR authorization. Deployed as a sidecar service for inbound/outbound FHIR messaging. |
| **Authentication** | Keycloak (self-hosted) or Auth0 | OAuth 2.0 / OpenID Connect / SMART on FHIR. MFA enforcement for EPCS workflows (NIST SP 800-63B AAL2). Role-based access control with per-location permissions. |
| **Infrastructure** | Docker + Kubernetes (Helm charts) | Supports both self-hosted (independent pharmacy on-premise, hospital data center) and cloud (AWS/GCP/Azure). Multi-tenant isolation via namespace + RLS. |
| **Monitoring** | OpenTelemetry + Grafana + Loki | Distributed tracing across microservices, HIPAA-compliant log aggregation, pharmacy operations dashboards. |
| **CI/CD** | GitHub Actions | Automated testing, SAST (Semgrep), dependency scanning (Snyk), HIPAA compliance checks, container builds. |

### Standards Implementation Priority

| Standard | Phase | Notes |
|----------|-------|-------|
| HIPAA Security Rule (encryption, access control, audit logging) | Phase 1 | Foundational -- every component must be HIPAA-compliant from day one. |
| NCPDP SCRIPT v2022011 (e-prescribing) | Phase 2 | Core prescription intake pathway. |
| NCPDP Telecommunication D.0 (claims adjudication) | Phase 3 | Real-time claims processing. Architect for F6 migration from the start. |
| DEA 21 CFR 1300-1321 (controlled substances) | Phase 3 | Chain-of-custody audit trail, EPCS receipt. |
| RxNorm / NDC mapping | Phase 2 | Drug master data foundation. |
| HL7 FHIR R4 (medication resources) | Phase 5 | EHR integration layer. |
| GS1/DSCSA (drug serialization) | Phase 6 | Track-and-trace at receiving and dispensing. |
| NCPDP Version F6 | Phase 7 | Mandatory migration by Feb 2028. |
| HL7 FHIR Da Vinci PAS (prior authorization) | Phase 8 | Electronic prior authorization. |

---

## Project Structure

```
pharmacy-management-system/
  apps/
    api/                          # NestJS backend (core API)
      src/
        modules/
          auth/                   # Authentication, RBAC, MFA
          organizations/          # Multi-tenant org/location management
          patients/               # Patient demographics, allergies, insurance
          drugs/                  # Drug master data, RxNorm, NDC
          prescriptions/          # Prescription intake, workflow queue
          dispensing/             # Dispensing workflow, DUR alerts
          claims/                 # NCPDP D.0/F6 claims adjudication
          inventory/              # Stock management, reorder, lot tracking
          controlled-substances/  # DEA-compliant CS logging, PDMP
          clinical-services/      # Immunizations, MTM, POCT
          prior-auth/             # Prior authorization workflow
          pos/                    # Point-of-sale, patient payments
          audit/                  # HIPAA audit logging
          fhir/                   # FHIR R4 resource endpoints
          integrations/           # Surescripts, RxNorm API, openFDA
        graph/                    # Graph layer (drug interactions, knowledge graph)
        common/                   # Shared guards, interceptors, filters
        config/                   # Environment, feature flags
    web/                          # Next.js frontend
      src/
        app/
          (auth)/                 # Login, MFA
          (pharmacy)/
            dashboard/            # KPI dashboard
            queue/                # Dispensing queue
            prescriptions/        # Prescription management
            patients/             # Patient profiles
            inventory/            # Inventory management
            claims/               # Claims management
            reports/              # Reporting
            settings/             # Organization settings
    ai/                           # Python AI/ML services
      src/
        ddi/                      # Drug-drug interaction prediction (GNN)
        adherence/                # Adherence risk scoring
        inventory-forecast/       # Demand forecasting
        pa-agent/                 # Prior authorization agent
  packages/
    ncpdp/                        # NCPDP SCRIPT & Telecommunication parsers
    fhir-resources/               # FHIR R4 resource type definitions
    drug-database/                # Drug master data sync (RxNorm, NDC)
    shared-types/                 # Shared TypeScript types
  infrastructure/
    docker/                       # Dockerfiles
    helm/                         # Kubernetes Helm charts
    terraform/                    # Cloud infrastructure
    migrations/                   # Database migrations (Prisma or Drizzle)
  docs/
    standards/                    # Standards implementation guides
    api/                          # OpenAPI specs
    architecture/                 # Architecture decision records
```

---

## Phase Dependency Graph

```
Phase 1: Foundation & Security
    |
    v
Phase 2: Drug Data & Prescription Intake
    |
    v
Phase 3: Dispensing Workflow & Claims --------+
    |                                         |
    v                                         v
Phase 4: Inventory & Controlled Substances    Phase 5: FHIR & EHR Integration
    |                                         |
    v                                         v
Phase 6: Clinical Services & DSCSA           Phase 7: AI-Enhanced DUR & Adherence
    |                                         |
    +----------------+------------------------+
                     |
                     v
           Phase 8: Prior Authorization & RTBC
                     |
                     v
           Phase 9: AI Inventory & Forecasting
                     |
                     v
           Phase 10: Analytics & Reporting
                     |
                     v
           Phase 11: Multi-Location & Chain Features
                     |
                     v
           Phase 12: MCP Server & AI Agent Platform
```

**Critical path:** Phases 1 -> 2 -> 3 -> 4 (MVP dispensing workflow)
**Parallel tracks:** Phase 5 can begin once Phase 3 is stable. Phase 7 can begin once Phase 3 is stable.

---

## Phase 1: Foundation, Security & Multi-Tenancy

**Goal:** Establish the core infrastructure, database schema, authentication, RBAC, and HIPAA-compliant audit logging. No pharmacy-specific business logic yet -- this phase builds the platform every subsequent phase depends on.

**Duration:** 4-5 weeks

### Task 1.1: Database Schema & Multi-Tenancy

**What:** Set up PostgreSQL with the hybrid relational + JSONB schema for organizations, pharmacy locations, and tenant isolation via Row-Level Security.

**Design:**

```typescript
// migrations/001_organizations.sql
// Creates organizations and pharmacy_locations tables per Data Model Suggestion 3
// Enables RLS on pharmacy_locations with tenant_isolation policy

// apps/api/src/modules/organizations/organization.entity.ts
@Entity('organizations')
export class Organization {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column()
  name: string;

  @Column({ type: 'varchar', length: 50 })
  orgType: 'independent' | 'chain' | 'hospital' | 'ltc' | 'specialty';

  @Column({ type: 'varchar', length: 20, nullable: true })
  deaNumber: string | null;

  @Column({ type: 'varchar', length: 10, nullable: true })
  npi: string | null;

  @Column({ type: 'varchar', length: 10, nullable: true })
  ncpdpId: string | null;

  @Column({ type: 'jsonb', default: '{}' })
  settings: Record<string, unknown>;

  @Column({ default: true })
  isActive: boolean;
}

// apps/api/src/common/middleware/tenant.middleware.ts
@Injectable()
export class TenantMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    const orgId = req.user?.organizationId;
    if (orgId) {
      // Set RLS context for all queries in this request
      this.dataSource.query(`SET LOCAL app.current_org_id = '${orgId}'`);
    }
    next();
  }
}
```

**Testing:**
- Unit: Organization CRUD operations create/read/update correctly
- Unit: RLS policy blocks cross-tenant data access -- user in org A cannot read org B locations
- Integration: Create two organizations with locations; verify queries scoped to tenant
- Migration: Schema migration runs cleanly on empty database and is idempotent

### Task 1.2: Authentication & MFA

**What:** Implement OAuth 2.0 / OIDC authentication with support for MFA (TOTP), meeting NIST SP 800-63B AAL2 for EPCS-eligible users.

**Design:**

```typescript
// apps/api/src/modules/auth/auth.module.ts
@Module({
  imports: [
    PassportModule.register({ defaultStrategy: 'jwt' }),
    JwtModule.registerAsync({
      useFactory: (config: ConfigService) => ({
        secret: config.get('JWT_SECRET'),
        signOptions: { expiresIn: '15m' },
      }),
      inject: [ConfigService],
    }),
  ],
  providers: [AuthService, JwtStrategy, LocalStrategy, MfaService],
  controllers: [AuthController],
})
export class AuthModule {}

// apps/api/src/modules/auth/mfa.service.ts
@Injectable()
export class MfaService {
  generateSecret(user: User): { secret: string; qrCodeUrl: string } {
    const secret = authenticator.generateSecret();
    const otpAuthUrl = authenticator.keyuri(user.email, 'PharmacyMgmt', secret);
    return { secret, qrCodeUrl: otpAuthUrl };
  }

  verifyToken(secret: string, token: string): boolean {
    return authenticator.verify({ secret, token });
  }
}

// JWT payload includes orgId for RLS
interface JwtPayload {
  sub: string;        // user ID
  email: string;
  orgId: string;      // organization ID for tenant isolation
  locId: string[];    // authorized location IDs
  roles: string[];
  mfaVerified: boolean;
  iat: number;
  exp: number;
}
```

**Testing:**
- Unit: Login with valid credentials returns JWT with correct claims
- Unit: Login with invalid credentials returns 401
- Unit: MFA secret generation produces valid TOTP secret
- Unit: MFA verification accepts valid TOTP code, rejects expired/invalid code
- Integration: Full login flow -> MFA challenge -> MFA verify -> authenticated session
- Security: JWT tokens expire correctly; refresh token rotation works; brute-force lockout after 5 failed attempts

### Task 1.3: Role-Based Access Control (RBAC)

**What:** Implement permission-based authorization with user types (pharmacist, tech, admin, manager, clerk) and per-location role assignments.

**Design:**

```typescript
// apps/api/src/modules/auth/permissions.enum.ts
export enum Permission {
  RX_VIEW = 'rx.view',
  RX_ENTER = 'rx.enter',
  RX_VERIFY = 'rx.verify',       // Pharmacist only
  RX_DISPENSE = 'rx.dispense',
  CS_ACCESS = 'cs.access',       // Controlled substance access
  CS_COUNT = 'cs.count',
  CS_DESTROY = 'cs.destroy',
  INVENTORY_VIEW = 'inventory.view',
  INVENTORY_ADJUST = 'inventory.adjust',
  PATIENT_VIEW = 'patient.view',
  PATIENT_EDIT = 'patient.edit',
  CLAIMS_SUBMIT = 'claims.submit',
  REPORTS_VIEW = 'reports.view',
  ADMIN_USERS = 'admin.users',
  ADMIN_SETTINGS = 'admin.settings',
}

// apps/api/src/common/guards/permissions.guard.ts
@Injectable()
export class PermissionsGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const requiredPermissions = this.reflector.get<Permission[]>(
      'permissions', context.getHandler()
    );
    const user = context.switchToHttp().getRequest().user;
    const locationId = context.switchToHttp().getRequest().params.locationId;

    return requiredPermissions.every(permission =>
      user.hasPermission(permission, locationId)
    );
  }
}

// Usage on controller endpoints:
@RequirePermissions(Permission.RX_VERIFY)
@Post(':id/verify')
async verifyPrescription(@Param('id') id: string) { ... }
```

**Testing:**
- Unit: Pharmacist role has RX_VERIFY permission; tech role does not
- Unit: Permission check for location-scoped role passes for authorized location, fails for unauthorized
- Unit: Admin can manage users; clerk cannot
- Integration: API endpoint with @RequirePermissions returns 403 for unauthorized user
- Integration: User with multi-location access can access both locations but not a third

### Task 1.4: HIPAA Audit Logging

**What:** Implement comprehensive audit logging for all PHI access, stored in partitioned audit_log table. Every read, write, and export of patient data creates an audit entry.

**Design:**

```typescript
// apps/api/src/modules/audit/audit.interceptor.ts
@Injectable()
export class AuditInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const request = context.switchToHttp().getRequest();
    const user = request.user;

    return next.handle().pipe(
      tap(async (response) => {
        await this.auditService.log({
          organizationId: user.orgId,
          userId: user.sub,
          action: this.mapHttpMethodToAction(request.method),
          resourceType: this.extractResourceType(request.route.path),
          resourceId: request.params.id,
          ipAddress: request.ip,
          userAgent: request.headers['user-agent'],
          phiAccessed: this.isPhiResource(request.route.path),
          changes: request.method !== 'GET' ? {
            old: request.body._previousState,
            new: request.body
          } : undefined,
        });
      }),
    );
  }
}

// Monthly partition creation (run via cron)
// CREATE TABLE audit_log_2026_06 PARTITION OF audit_log
//   FOR VALUES FROM ('2026-06-01') TO ('2026-07-01');
```

**Testing:**
- Unit: GET /patients/:id creates audit entry with phiAccessed=true
- Unit: PUT /patients/:id creates audit entry with old/new values captured
- Unit: Audit entries include IP address and user agent
- Integration: Query audit_log by user_id returns all actions for that user
- Integration: Query audit_log with phi_accessed=true returns only PHI access entries
- Performance: Audit logging adds less than 5ms latency per request
- Partition: Monthly partition creation works; queries spanning partitions return correct results

### Task 1.5: Encryption & Data Protection

**What:** Implement AES-256 encryption at rest for PHI fields, TLS 1.3 for all communications, and encryption key management.

**Design:**

```typescript
// apps/api/src/common/crypto/encryption.service.ts
@Injectable()
export class EncryptionService {
  private readonly algorithm = 'aes-256-gcm';

  encrypt(plaintext: string): EncryptedValue {
    const iv = randomBytes(16);
    const cipher = createCipheriv(this.algorithm, this.key, iv);
    const encrypted = Buffer.concat([cipher.update(plaintext, 'utf8'), cipher.final()]);
    const authTag = cipher.getAuthTag();
    return {
      ciphertext: encrypted.toString('base64'),
      iv: iv.toString('base64'),
      authTag: authTag.toString('base64'),
    };
  }

  decrypt(encrypted: EncryptedValue): string {
    const decipher = createDecipheriv(this.algorithm, this.key,
      Buffer.from(encrypted.iv, 'base64'));
    decipher.setAuthTag(Buffer.from(encrypted.authTag, 'base64'));
    return decipher.update(encrypted.ciphertext, 'base64', 'utf8') + decipher.final('utf8');
  }
}

// Applied to sensitive patient fields via TypeORM transformer
@Column({
  type: 'jsonb',
  transformer: new EncryptedColumnTransformer(encryptionService),
})
ssnLastFour: string;
```

**Testing:**
- Unit: Encrypt then decrypt returns original plaintext
- Unit: Decryption with wrong key throws error
- Unit: SSN field stored in database is encrypted ciphertext, not plaintext
- Integration: Patient API returns decrypted SSN to authorized user
- Security: Database dump does not contain readable PHI in encrypted columns
- Security: All API endpoints enforce TLS; HTTP requests are redirected to HTTPS

### Definition of Done -- Phase 1

- [ ] PostgreSQL database running with hybrid schema (organizations, locations, users)
- [ ] Row-Level Security enforced -- cross-tenant access is impossible at database level
- [ ] JWT-based authentication with 15-minute access tokens and refresh token rotation
- [ ] TOTP MFA enrollment and verification working for pharmacist users
- [ ] RBAC with 15+ permissions enforced on all API endpoints
- [ ] Audit log captures every PHI access with user, timestamp, IP, and action
- [ ] Audit log partitioned by month; partition creation automated
- [ ] AES-256-GCM encryption on SSN and other sensitive fields
- [ ] TLS 1.3 enforced on all endpoints
- [ ] Docker Compose for local development (PostgreSQL, Redis, API)
- [ ] CI pipeline: lint, type-check, unit tests, integration tests, SAST scan
- [ ] 90%+ code coverage on auth, RBAC, and audit modules

---

## Phase 2: Drug Data & Prescription Intake

**Goal:** Build the drug master data foundation (RxNorm, NDC mapping) and implement prescription intake from e-prescribing (NCPDP SCRIPT) and manual entry. Establish the patient management module.

**Duration:** 5-6 weeks

**Dependencies:** Phase 1 complete

### Task 2.1: Drug Master Data & RxNorm Integration

**What:** Create the drugs table with RxNorm/NDC mapping. Build a sync service that pulls drug data from the NLM RxNorm API and FDA NDC directory, populating the local drug database.

**Design:**

```typescript
// packages/drug-database/src/rxnorm-sync.service.ts
@Injectable()
export class RxNormSyncService {
  private readonly baseUrl = 'https://rxnav.nlm.nih.gov/REST';

  async syncDrugByRxcui(rxcui: string): Promise<Drug> {
    const [properties, ndcs, relatedInfo] = await Promise.all([
      this.httpService.get(`${this.baseUrl}/rxcui/${rxcui}/properties`),
      this.httpService.get(`${this.baseUrl}/rxcui/${rxcui}/ndcs`),
      this.httpService.get(`${this.baseUrl}/rxcui/${rxcui}/allrelated`),
    ]);

    return this.drugRepository.upsert({
      rxcui,
      name: properties.data.properties.name,
      ndc: ndcs.data.ndcGroup?.ndcList?.ndc?.[0],
      strength: this.extractStrength(properties.data),
      doseForm: this.extractDoseForm(properties.data),
      drugData: {
        allNdcs: ndcs.data.ndcGroup?.ndcList?.ndc || [],
        ingredients: this.extractIngredients(relatedInfo.data),
        therapeuticClass: this.extractClass(relatedInfo.data),
      },
    });
  }

  // Batch sync: pull all drugs commonly dispensed
  async syncCommonDrugs(): Promise<number> {
    // Top 300 drugs by dispensing volume
    const commonRxcuis = await this.loadCommonDrugList();
    let synced = 0;
    for (const rxcui of commonRxcuis) {
      await this.syncDrugByRxcui(rxcui);
      synced++;
      // Rate limit: 20 req/sec per RxNorm API terms
      await this.rateLimiter.throttle();
    }
    return synced;
  }
}

// Drug search with fuzzy matching
@Injectable()
export class DrugSearchService {
  async search(query: string): Promise<Drug[]> {
    return this.drugRepository
      .createQueryBuilder('d')
      .where("to_tsvector('english', d.name) @@ plainto_tsquery(:query)", { query })
      .orWhere('d.ndc = :ndc', { ndc: query.replace(/-/g, '') })
      .orWhere('d.rxcui = :rxcui', { rxcui: query })
      .orderBy("ts_rank(to_tsvector('english', d.name), plainto_tsquery(:query))", 'DESC')
      .limit(20)
      .getMany();
  }
}
```

**Testing:**
- Unit: RxNorm sync correctly maps API response to drug entity for Lisinopril 10mg (RxCUI 197361)
- Unit: Drug search returns results for partial name "lisino", full name "lisinopril", NDC "00093071001", and RxCUI "197361"
- Unit: Fuzzy search handles common misspellings ("lisnopril" -> "lisinopril")
- Integration: Full sync of 10 test drugs from RxNorm API populates drugs table with correct RxCUI, NDC, and ingredient data
- Integration: Rate limiting stays under 20 req/sec to RxNorm API
- Data: Verify top 50 most dispensed drugs have correct strength, dose form, and DEA schedule after sync

### Task 2.2: Patient Management

**What:** Implement patient CRUD with demographics, allergies, and insurance information. Patient data uses the hybrid model: core fields are relational, variable fields (demographics, insurance array, allergies array) are JSONB.

**Design:**

```typescript
// apps/api/src/modules/patients/patient.service.ts
@Injectable()
export class PatientService {
  async create(orgId: string, dto: CreatePatientDto): Promise<Patient> {
    const patient = this.patientRepo.create({
      organizationId: orgId,
      firstName: dto.firstName,
      lastName: dto.lastName,
      dateOfBirth: dto.dateOfBirth,
      gender: dto.gender,
      phonePrimary: dto.phone,
      email: dto.email,
      address: dto.address,         // JSONB
      demographics: dto.demographics, // JSONB: weight, height, renal function
      allergies: dto.allergies || [], // JSONB array
      insurance: dto.insurance || [], // JSONB array
    });
    return this.patientRepo.save(patient);
  }

  async findWithAllergyCheck(patientId: string, drugRxcui: string): Promise<{
    patient: Patient;
    allergyAlerts: AllergyAlert[];
  }> {
    const patient = await this.patientRepo.findOneOrFail({ where: { id: patientId } });
    const allergyAlerts = this.checkAllergies(patient.allergies, drugRxcui);
    return { patient, allergyAlerts };
  }
}
```

**Testing:**
- Unit: Create patient stores all fields correctly including JSONB demographics
- Unit: Update patient insurance array adds new plan without overwriting existing
- Unit: Allergy check detects drug-class allergy (patient allergic to "Penicillin" class, prescribed Amoxicillin)
- Unit: Patient search by last name + DOB returns correct results
- Integration: JSONB GIN index on allergies enables fast @> containment queries
- HIPAA: Patient create/read/update all generate audit log entries with phiAccessed=true
- Validation: Reject patient creation with missing required fields (firstName, lastName, dateOfBirth)

### Task 2.3: Prescriber Management

**What:** Implement prescriber records with NPI validation against the NPPES API. Auto-lookup prescriber details when an NPI is entered.

**Design:**

```typescript
// apps/api/src/modules/prescribers/nppes.service.ts
@Injectable()
export class NppesService {
  private readonly baseUrl = 'https://npiregistry.cms.hhs.gov/api/';

  async lookupByNpi(npi: string): Promise<NppesResult | null> {
    const response = await this.httpService.get(this.baseUrl, {
      params: { number: npi, version: '2.1' },
    });
    const result = response.data.results?.[0];
    if (!result) return null;
    return {
      npi: result.number,
      firstName: result.basic.first_name,
      lastName: result.basic.last_name,
      suffix: result.basic.credential,
      specialty: result.taxonomies?.find(t => t.primary)?.desc,
    };
  }
}
```

**Testing:**
- Unit: NPPES lookup for valid NPI returns prescriber details
- Unit: NPPES lookup for invalid NPI returns null
- Integration: Creating a prescriber with NPI auto-populates name and specialty from NPPES
- Integration: Prescriber last_verified_at timestamp updates on re-verification

### Task 2.4: NCPDP SCRIPT Parser & Prescription Intake

**What:** Build the NCPDP SCRIPT v2022011 message parser for NEWRX (new prescription), REFREQ (refill request), and CANRX (cancellation). Implement prescription intake from e-prescribe and manual entry.

**Design:**

```typescript
// packages/ncpdp/src/script/parser.ts
export class NcpdpScriptParser {
  parseNewRx(xml: string): ParsedNewRx {
    const doc = parseXml(xml);
    return {
      messageId: doc.get('//MessageID')?.text(),
      prescriber: {
        npi: doc.get('//Prescriber/NonVeterinarian/Identification/NPI')?.text(),
        deaNumber: doc.get('//Prescriber/NonVeterinarian/Identification/DEANumber')?.text(),
        lastName: doc.get('//Prescriber/NonVeterinarian/Name/LastName')?.text(),
        firstName: doc.get('//Prescriber/NonVeterinarian/Name/FirstName')?.text(),
      },
      patient: {
        lastName: doc.get('//Patient/HumanPatient/Name/LastName')?.text(),
        firstName: doc.get('//Patient/HumanPatient/Name/FirstName')?.text(),
        dateOfBirth: doc.get('//Patient/HumanPatient/DateOfBirth/Date')?.text(),
        gender: doc.get('//Patient/HumanPatient/Gender')?.text(),
      },
      medication: {
        drugDescription: doc.get('//MedicationPrescribed/DrugDescription')?.text(),
        ndc: doc.get('//MedicationPrescribed/DrugCoded/ProductCode/Code')?.text(),
        quantity: parseFloat(doc.get('//MedicationPrescribed/Quantity/Value')?.text() || '0'),
        daysSupply: parseInt(doc.get('//MedicationPrescribed/DaysSupply')?.text() || '0'),
        refills: parseInt(doc.get('//MedicationPrescribed/Refills/Value')?.text() || '0'),
        sig: doc.get('//MedicationPrescribed/Sig/SigText')?.text(),
        dawCode: doc.get('//MedicationPrescribed/Substitutions')?.text() || '0',
      },
      isControlled: this.isControlledSubstance(doc),
      writtenDate: doc.get('//MedicationPrescribed/WrittenDate/Date')?.text(),
    };
  }
}

// apps/api/src/modules/prescriptions/prescription-intake.service.ts
@Injectable()
export class PrescriptionIntakeService {
  async receiveEPrescription(scriptXml: string, locationId: string): Promise<Prescription> {
    const parsed = this.scriptParser.parseNewRx(scriptXml);

    // 1. Find or create patient
    const patient = await this.patientService.findOrCreate(parsed.patient);

    // 2. Find or create prescriber (validate NPI)
    const prescriber = await this.prescriberService.findOrCreate(parsed.prescriber);

    // 3. Resolve drug by NDC -> RxCUI
    const drug = await this.drugService.findByNdc(parsed.medication.ndc);

    // 4. Create prescription record
    const prescription = await this.prescriptionRepo.save({
      organizationId: this.getOrgId(),
      locationId,
      rxNumber: await this.generateRxNumber(locationId),
      patientId: patient.id,
      prescriberId: prescriber.id,
      drugId: drug.id,
      quantityPrescribed: parsed.medication.quantity,
      daysSupply: parsed.medication.daysSupply,
      refillsAuthorized: parsed.medication.refills,
      refillsRemaining: parsed.medication.refills,
      sigText: parsed.medication.sig,
      dawCode: parsed.medication.dawCode,
      origin: 'e_prescribe',
      status: 'received',
      isControlled: parsed.isControlled,
      deaSchedule: drug.deaSchedule,
      writtenDate: parsed.writtenDate,
      rxData: {
        scriptMessageId: parsed.messageId,
        epcsData: parsed.isControlled ? { verified: true } : undefined,
      },
    });

    return prescription;
  }

  async manualEntry(dto: ManualPrescriptionDto, locationId: string): Promise<Prescription> {
    // Similar flow but with manual input validation
    // Requires pharmacist-level permission
  }

  private async generateRxNumber(locationId: string): Promise<string> {
    // Atomic counter per location
    const seq = await this.sequenceService.next(`rx-${locationId}`);
    return `RX-${seq.toString().padStart(8, '0')}`;
  }
}
```

**Testing:**
- Unit: Parse valid NCPDP SCRIPT NEWRX XML extracts all fields correctly
- Unit: Parse NEWRX with controlled substance correctly identifies DEA schedule and EPCS verification
- Unit: Parse malformed SCRIPT XML returns validation error, not crash
- Unit: Rx number generation is sequential and unique per location
- Integration: E-prescribe intake creates prescription with status "received", linked to patient, prescriber, and drug
- Integration: Manual entry requires RX_ENTER permission; unauthenticated request returns 403
- Integration: Duplicate SCRIPT message ID is detected and rejected (idempotency)
- E2E: Frontend prescription intake form submits valid data and prescription appears in queue

### Task 2.5: Prescription Queue UI

**What:** Build the pharmacist-facing dispensing queue showing incoming prescriptions sorted by priority, with status indicators and patient wait time.

**Design:**

```typescript
// apps/web/src/app/(pharmacy)/queue/page.tsx
export default async function DispensingQueue() {
  return (
    <div className="flex flex-col h-full">
      <QueueHeader />
      <div className="flex-1 overflow-auto">
        <QueueTable>
          {/* Columns: Priority | Rx# | Patient | Drug | Status | Wait Time | Assigned */}
          {/* Color-coded: red=urgent/CS, yellow=waiting>15min, green=new */}
          {/* Click row to open prescription detail/verification panel */}
        </QueueTable>
      </div>
      <QueueFooter stats={{ pending: 12, inProgress: 3, ready: 8 }} />
    </div>
  );
}

// Real-time updates via Server-Sent Events
// apps/api/src/modules/prescriptions/prescription-events.gateway.ts
@WebSocketGateway({ namespace: '/queue' })
export class PrescriptionEventsGateway {
  @SubscribeMessage('subscribe')
  handleSubscribe(client: Socket, locationId: string) {
    client.join(`queue:${locationId}`);
  }

  notifyQueueUpdate(locationId: string, prescription: Prescription) {
    this.server.to(`queue:${locationId}`).emit('queueUpdate', prescription);
  }
}
```

**Testing:**
- Unit: Queue sorts prescriptions by priority (controlled substances first, then by wait time)
- Unit: Queue filters by status (received, in_process, ready_for_pickup)
- Integration: New prescription appears in queue within 2 seconds via WebSocket
- Integration: Queue shows correct wait time (difference between received_at and now)
- Accessibility: Queue is keyboard-navigable; screen reader announces priority and status
- Performance: Queue renders 200+ prescriptions without visible lag

### Definition of Done -- Phase 2

- [ ] Drug database populated with top 300 most-dispensed drugs via RxNorm sync
- [ ] Drug search works by name (fuzzy), NDC, and RxCUI
- [ ] Patient CRUD with JSONB allergies, insurance, and demographics
- [ ] Prescriber records with NPI validation against NPPES API
- [ ] NCPDP SCRIPT NEWRX parser handles valid and malformed messages
- [ ] Prescription intake from e-prescribe and manual entry
- [ ] Prescription queue UI with real-time updates
- [ ] All PHI operations generate audit log entries
- [ ] 85%+ code coverage on prescription intake and drug database modules

---

## Phase 3: Dispensing Workflow & Claims Adjudication

**Goal:** Implement the complete dispensing workflow from prescription verification through drug dispensing to claim submission and patient pickup. This phase delivers the core operational loop of a pharmacy.

**Duration:** 6-7 weeks

**Dependencies:** Phase 2 complete

### Task 3.1: Dispensing Workflow Engine

**What:** Implement the multi-step dispensing workflow: data entry -> DUR review -> pharmacist verification -> fill -> final check -> ready for pickup. Each step has status transitions, assigned user tracking, and timestamp recording.

**Design:**

```typescript
// apps/api/src/modules/dispensing/dispensing-workflow.service.ts
@Injectable()
export class DispensingWorkflowService {
  private readonly transitions: Record<string, string[]> = {
    pending: ['data_entry'],
    data_entry: ['dur_review', 'pending'],
    dur_review: ['pharmacist_review', 'data_entry'],
    pharmacist_review: ['ready_to_fill', 'on_hold', 'data_entry'],
    ready_to_fill: ['filling'],
    filling: ['verification'],
    verification: ['ready_for_pickup', 'filling'],
    ready_for_pickup: ['picked_up', 'delivered'],
  };

  async transition(
    dispensingId: string,
    toStatus: string,
    userId: string,
  ): Promise<Dispensing> {
    const dispensing = await this.dispensingRepo.findOneOrFail({ where: { id: dispensingId } });

    if (!this.transitions[dispensing.status]?.includes(toStatus)) {
      throw new BadRequestException(
        `Cannot transition from ${dispensing.status} to ${toStatus}`
      );
    }

    // Role checks
    if (toStatus === 'pharmacist_review' || toStatus === 'verification') {
      await this.requireRole(userId, 'pharmacist');
    }

    dispensing.status = toStatus;
    if (toStatus === 'pharmacist_review') dispensing.verifiedBy = userId;
    if (toStatus === 'ready_for_pickup') dispensing.whenPrepared = new Date();
    if (toStatus === 'picked_up') dispensing.whenHandedOver = new Date();

    return this.dispensingRepo.save(dispensing);
  }
}
```

**Testing:**
- Unit: Valid workflow transition (data_entry -> dur_review) succeeds
- Unit: Invalid transition (pending -> picked_up) throws BadRequestException
- Unit: Pharmacist verification step requires pharmacist role; tech gets 403
- Unit: Timestamp fields (whenPrepared, whenHandedOver) set at correct workflow steps
- Integration: Full workflow from pending through picked_up tracks all status changes
- Integration: Concurrent verification attempts on same dispensing are serialized (optimistic locking)

### Task 3.2: Drug Utilization Review (DUR) Engine

**What:** Implement rule-based DUR checking for drug-drug interactions, drug-allergy interactions, dose range validation, and therapeutic duplication detection. Uses DrugBank API for interaction data and patient allergy records.

**Design:**

```typescript
// apps/api/src/modules/dispensing/dur/dur-engine.service.ts
@Injectable()
export class DurEngineService {
  async runDurChecks(dispensing: Dispensing, patient: Patient): Promise<DurAlert[]> {
    const alerts: DurAlert[] = [];

    // Get patient's active medication list
    const activeMeds = await this.prescriptionService.getActiveMedications(patient.id);

    // 1. Drug-Drug Interactions
    const ddiAlerts = await this.checkDrugDrugInteractions(
      dispensing.drugRxcui, activeMeds
    );
    alerts.push(...ddiAlerts);

    // 2. Drug-Allergy Interactions
    const allergyAlerts = this.checkDrugAllergyInteractions(
      dispensing.drugRxcui, patient.allergies
    );
    alerts.push(...allergyAlerts);

    // 3. Dose Range Validation
    const doseAlerts = await this.checkDoseRange(
      dispensing.drugRxcui,
      dispensing.quantityDispensed,
      dispensing.daysSupply,
      patient.demographics
    );
    alerts.push(...doseAlerts);

    // 4. Therapeutic Duplication
    const dupAlerts = this.checkTherapeuticDuplication(
      dispensing.drugRxcui, activeMeds
    );
    alerts.push(...dupAlerts);

    // Store alerts in dispensing JSONB
    return alerts;
  }

  private async checkDrugDrugInteractions(
    newDrugRxcui: string,
    activeMeds: ActiveMedication[]
  ): Promise<DurAlert[]> {
    const activeRxcuis = activeMeds.map(m => m.rxcui);
    // Query DrugBank API or local interaction cache
    const interactions = await this.drugInteractionService.checkInteractions(
      newDrugRxcui, activeRxcuis
    );
    return interactions.map(i => ({
      alertType: 'drug_drug',
      severity: i.severity,
      description: i.description,
      drugARxcui: newDrugRxcui,
      drugBRxcui: i.interactingDrugRxcui,
      source: i.source,
      outcome: 'pending',
    }));
  }
}
```

**Testing:**
- Unit: Lisinopril + Potassium triggers "moderate" drug-drug interaction alert
- Unit: Amoxicillin prescribed to patient with Penicillin allergy triggers "drug_allergy" alert with severity "severe"
- Unit: Two SSRIs prescribed simultaneously triggers "therapeutic_duplication" alert
- Unit: Dose of 200mg Lisinopril triggers "dose_range" alert (max normal dose is 80mg)
- Integration: DUR alerts stored in dispensing record and displayed on verification screen
- Integration: Pharmacist can override alert with documented reason; override stored with user ID
- Integration: DUR check completes in under 500ms for patient with 10 active medications

### Task 3.3: NCPDP Telecommunication D.0 Claims Engine

**What:** Build the claims adjudication engine that formats, submits, and processes NCPDP Telecommunication D.0 pharmacy claims to PBMs. Architect for F6 migration.

**Design:**

```typescript
// packages/ncpdp/src/telecom/claim-builder.ts
export class NcpdpClaimBuilder {
  buildBillingClaim(dispensing: Dispensing, insurance: PatientInsurance): NcpdpClaim {
    return {
      header: {
        transactionCode: 'B1',       // 103-A3: Billing
        bin: insurance.bin,           // 101-A1
        versionRelease: 'D0',        // 104-A4
        pcn: insurance.pcn,
        transactionCount: '1',
      },
      insurance: {
        groupId: insurance.groupNumber,    // 301-C1
        cardholderId: insurance.memberId,  // 302-C2
        personCode: insurance.personCode,  // 303-C3
      },
      claim: {
        rxServiceRefNo: dispensing.prescription.rxNumber,  // 402-D2
        productServiceId: dispensing.ndcDispensed,          // 407-D7
        quantityDispensed: dispensing.quantityDispensed,    // 442-E7
        daysSupply: dispensing.daysSupply,                  // 405-D5
        dawCode: dispensing.prescription.dawCode,           // 408-D8
        dateOfService: dispensing.whenPrepared,             // 401-D1
        ingredientCostSubmitted: dispensing.acquisitionCost, // 409-D9
        dispensingFeeSubmitted: dispensing.dispensingFee,    // 412-DC
        usualCustomaryCharge: dispensing.usualCustomary,    // 426-DQ
      },
    };
  }
}

// apps/api/src/modules/claims/claims.service.ts
@Injectable()
export class ClaimsService {
  async submitClaim(dispensingId: string): Promise<Claim> {
    const dispensing = await this.dispensingRepo.findOneOrFail({
      where: { id: dispensingId },
      relations: ['prescription', 'prescription.patient'],
    });

    const insurance = this.getPatientPrimaryInsurance(dispensing.prescription.patient);
    const ncpdpClaim = this.claimBuilder.buildBillingClaim(dispensing, insurance);

    // Submit via claims switch (Starlight API or direct switch)
    const response = await this.claimsSwitchService.submit(ncpdpClaim);

    const claim = this.claimRepo.create({
      dispensingId,
      transactionCode: 'B1',
      binNumber: insurance.bin,
      pcn: insurance.pcn,
      ndc: dispensing.ndcDispensed,
      quantity: dispensing.quantityDispensed,
      daysSupply: dispensing.daysSupply,
      dawCode: dispensing.prescription.dawCode,
      dateOfService: new Date(),
      ingredientCostSubmitted: dispensing.acquisitionCost,
      dispensingFeeSubmitted: dispensing.dispensingFee,
      status: response.accepted ? 'paid' : 'rejected',
      totalPaid: response.totalPaid,
      patientPay: response.patientPay,
      rejectCodes: response.rejectCodes,
      payerData: {
        ncpdpVersion: 'D.0',
        responseData: response.raw,
      },
      submittedAt: new Date(),
      respondedAt: new Date(),
    });

    return this.claimRepo.save(claim);
  }
}
```

**Testing:**
- Unit: Claim builder produces correctly formatted NCPDP D.0 fields for all required segments
- Unit: Claim with missing BIN number fails validation before submission
- Unit: Paid claim response correctly maps response fields (total paid, patient copay)
- Unit: Rejected claim captures reject codes array (e.g., ["70", "75"] for "product not covered" + "prior auth required")
- Integration: Claim submission round-trip with test PBM endpoint completes in under 3 seconds
- Integration: Claim reversal (B2 transaction) correctly reverses a previously paid claim
- Integration: Claim rebill (B3 transaction) works after a reversal
- Financial: Paid amounts and patient copay totals reconcile across claim and dispensing records

### Task 3.4: Point-of-Sale & Patient Pickup

**What:** Implement the POS workflow for patient prescription pickup: verification of patient identity, collection of copayment, signature capture, and counseling documentation.

**Design:**

```typescript
// apps/api/src/modules/pos/pos.service.ts
@Injectable()
export class PosService {
  async processPickup(dispensingId: string, dto: PickupDto): Promise<PickupResult> {
    const dispensing = await this.dispensingRepo.findOneOrFail({
      where: { id: dispensingId, status: 'ready_for_pickup' },
    });

    // 1. Verify patient identity (DOB check)
    if (dto.dateOfBirth !== dispensing.prescription.patient.dateOfBirth) {
      throw new BadRequestException('Patient identity verification failed');
    }

    // 2. Process payment
    const payment = await this.paymentService.collectCopay(
      dispensing.patientCopay,
      dto.paymentMethod
    );

    // 3. Record signature
    if (dto.signatureDataUrl) {
      await this.signatureService.store(dispensingId, dto.signatureDataUrl);
    }

    // 4. Document counseling
    dispensing.dispensingData = {
      ...dispensing.dispensingData,
      counseling: {
        offered: true,
        completed: dto.counselingAccepted,
        counseledBy: dto.counselingAccepted ? dto.pharmacistId : null,
        method: 'face_to_face',
      },
      delivery: {
        method: 'pickup',
        signatureUrl: `/signatures/${dispensingId}.png`,
      },
    };

    // 5. Transition to picked_up
    dispensing.status = 'picked_up';
    dispensing.whenHandedOver = new Date();

    return {
      dispensing: await this.dispensingRepo.save(dispensing),
      receipt: await this.generateReceipt(dispensing, payment),
    };
  }
}
```

**Testing:**
- Unit: Pickup with incorrect DOB is rejected
- Unit: Copay collection processes correct amount
- Unit: Signature data is stored and retrievable
- Unit: Counseling refusal is documented (offered=true, completed=false)
- Integration: Full pickup flow transitions dispensing to "picked_up" with whenHandedOver timestamp
- Integration: Receipt generation includes Rx number, drug, quantity, copay, and pharmacy info

### Definition of Done -- Phase 3

- [ ] Complete dispensing workflow (7 steps) with status transitions and role enforcement
- [ ] DUR engine checks drug-drug, drug-allergy, dose range, and therapeutic duplication
- [ ] DUR alerts displayable and overridable by pharmacist with documented reason
- [ ] NCPDP D.0 claim builder produces spec-compliant billing, reversal, and rebill transactions
- [ ] Claims submission to test PBM switch endpoint works end-to-end
- [ ] POS pickup flow with identity verification, payment, signature, and counseling
- [ ] Pharmacist verification UI with DUR alert display and override workflow
- [ ] Claims dashboard showing paid, rejected, and pending claims
- [ ] 85%+ coverage on dispensing workflow, DUR engine, and claims modules

---

## Phase 4: Inventory Management & Controlled Substances

**Goal:** Implement inventory tracking (stock levels, reorder points, lot tracking), controlled substance chain-of-custody logging per DEA requirements, and PDMP reporting integration.

**Duration:** 5-6 weeks

**Dependencies:** Phase 3 complete

### Task 4.1: Inventory Tracking

**What:** Build inventory management with per-location, per-NDC stock tracking, lot-level detail in JSONB, reorder point alerts, and automated low-stock notifications.

**Design:**

```typescript
// apps/api/src/modules/inventory/inventory.service.ts
@Injectable()
export class InventoryService {
  async adjustOnDispensing(dispensing: Dispensing): Promise<void> {
    const inventory = await this.inventoryRepo.findOne({
      where: { locationId: dispensing.locationId, ndc: dispensing.ndcDispensed },
    });

    // Deduct quantity
    inventory.quantityOnHand -= dispensing.quantityDispensed;
    inventory.lastDispensedAt = new Date();

    // Update lot data (FIFO deduction from JSONB lot_data array)
    inventory.lotData = this.deductFromLots(
      inventory.lotData, dispensing.quantityDispensed
    );

    // Create transaction record
    await this.inventoryTxRepo.save({
      inventoryId: inventory.id,
      locationId: dispensing.locationId,
      transactionType: 'dispensed',
      quantityChange: -dispensing.quantityDispensed,
      quantityAfter: inventory.quantityOnHand,
      performedBy: dispensing.dispensedBy,
      referenceId: dispensing.id,
      details: {
        prescriptionId: dispensing.prescriptionId,
        lotNumber: dispensing.dispensingData?.lotNumber,
      },
    });

    await this.inventoryRepo.save(inventory);

    // Check reorder alert
    if (inventory.quantityOnHand <= inventory.reorderPoint) {
      await this.alertService.sendLowStockAlert(inventory);
    }
  }

  async receiveStock(dto: ReceiveStockDto): Promise<InventoryTransaction> {
    // Add to inventory, update lot_data JSONB, create transaction
  }

  async cycleCount(dto: CycleCountDto): Promise<InventoryTransaction> {
    // Record physical count, flag discrepancies
  }
}
```

**Testing:**
- Unit: Dispensing deducts correct quantity from inventory
- Unit: Low-stock alert fires when quantity_on_hand falls to or below reorder_point
- Unit: Stock receipt increases quantity and adds lot to lot_data JSONB array
- Unit: Cycle count creates adjustment transaction when count differs from system
- Integration: Concurrent dispensings from same inventory item serialize correctly (no negative stock race condition)
- Integration: Inventory transaction history is complete and chronological
- DSCSA: Lot number and serial number recorded on receipt transactions

### Task 4.2: Controlled Substance Chain-of-Custody

**What:** Implement DEA-compliant controlled substance logging with perpetual inventory, two-person witness requirements for Schedule II, and PDMP reporting data collection.

**Design:**

```typescript
// apps/api/src/modules/controlled-substances/cs-log.service.ts
@Injectable()
export class ControlledSubstanceLogService {
  async logAction(dto: CsLogDto): Promise<ControlledSubstanceLog> {
    // Schedule II requires witness for destruction, count verification
    if (dto.deaSchedule === 'II' && ['destroyed', 'count_verified'].includes(dto.action)) {
      if (!dto.witnessedBy) {
        throw new BadRequestException('Schedule II actions require a witness');
      }
      if (dto.witnessedBy === dto.performedBy) {
        throw new BadRequestException('Witness must be a different person');
      }
    }

    const lastBalance = await this.getLastBalance(dto.locationId, dto.ndc);
    const newBalance = dto.action === 'received'
      ? lastBalance + dto.quantity
      : lastBalance - dto.quantity;

    if (newBalance < 0) {
      throw new BadRequestException('Controlled substance balance cannot go negative');
    }

    const entry = this.csLogRepo.create({
      locationId: dto.locationId,
      drugPackageId: dto.drugPackageId,
      deaSchedule: dto.deaSchedule,
      action: dto.action,
      quantity: dto.quantity,
      balanceAfter: newBalance,
      performedBy: dto.performedBy,
      witnessedBy: dto.witnessedBy,
      prescriptionId: dto.prescriptionId,
      dispensingId: dto.dispensingId,
      pdmpReported: false,
    });

    const saved = await this.csLogRepo.save(entry);

    // Queue PDMP reporting
    if (dto.action === 'dispensed') {
      await this.pdmpQueue.add('report', {
        csLogId: saved.id,
        stateCode: dto.stateCode,
      });
    }

    return saved;
  }
}

// apps/api/src/modules/controlled-substances/pdmp-reporter.service.ts
@Processor('pdmp')
export class PdmpReporterService {
  @Process('report')
  async reportToState(job: Job<PdmpReportData>): Promise<void> {
    // Format and submit to state PDMP gateway (varies by state)
    // Update cs_log entry with pdmp_reported=true and report date
  }
}
```

**Testing:**
- Unit: Schedule II destruction without witness is rejected
- Unit: Self-witnessed action (performedBy === witnessedBy) is rejected
- Unit: Balance cannot go negative
- Unit: Dispensing action queues PDMP report
- Integration: Complete chain of custody: receive -> dispense -> dispense -> count -> matches expected balance
- Integration: Discrepancy flagged when physical count differs from perpetual inventory
- Integration: PDMP report job processes and marks entry as reported
- Compliance: CS log entries are immutable (UPDATE and DELETE blocked by application-level checks)

### Task 4.3: Inventory Management UI

**What:** Build the inventory dashboard showing stock levels, low-stock alerts, lot/expiration tracking, and controlled substance perpetual inventory view.

**Design:**

```typescript
// apps/web/src/app/(pharmacy)/inventory/page.tsx
// Dashboard with:
// - Stock level grid sortable by NDC, drug name, quantity, days until reorder
// - Low-stock alert panel (red/yellow indicators)
// - Expiring lots panel (lots expiring within 90 days)
// - Controlled substance tab with perpetual inventory and last count date
// - Receive stock modal with lot number, quantity, serial number fields
// - Cycle count workflow
```

**Testing:**
- Unit: Low-stock items highlighted in red when at or below reorder point
- Unit: Expiring lots panel shows lots within 90-day window
- Integration: Receive stock form creates inventory transaction and updates display
- Integration: Controlled substance perpetual inventory matches cs_log balance_after
- Accessibility: All inventory forms are keyboard-accessible

### Definition of Done -- Phase 4

- [ ] Inventory tracks stock by location/NDC/lot with reorder points
- [ ] Stock automatically deducted on dispensing, added on receipt
- [ ] Low-stock alerts generated and visible in dashboard
- [ ] Controlled substance logging with perpetual inventory and witness requirements
- [ ] PDMP reporting data collected and queued for submission
- [ ] Cycle count workflow with discrepancy detection
- [ ] Inventory dashboard with stock levels, expiring lots, and CS perpetual inventory
- [ ] 85%+ coverage on inventory and controlled substance modules

---

## Phase 5: FHIR & EHR Integration

**Goal:** Implement HL7 FHIR R4 API endpoints for medication resources, enabling integration with EHR systems. Deploy SMART on FHIR authorization for third-party app access.

**Duration:** 5-6 weeks

**Dependencies:** Phase 3 complete (can run in parallel with Phase 4)

### Task 5.1: FHIR Resource Endpoints

**What:** Expose FHIR R4 MedicationRequest, MedicationDispense, Patient, and Medication resources via a conformant FHIR API. Align with US Core Implementation Guide profiles.

**Design:**

```typescript
// apps/api/src/modules/fhir/medication-request.mapper.ts
export class MedicationRequestMapper {
  toFhir(prescription: Prescription): fhir4.MedicationRequest {
    return {
      resourceType: 'MedicationRequest',
      id: prescription.id,
      status: this.mapStatus(prescription.status),
      intent: 'order',
      medicationCodeableConcept: {
        coding: [{
          system: 'http://www.nlm.nih.gov/research/umls/rxnorm',
          code: prescription.drug.rxcui,
          display: prescription.drug.name,
        }],
      },
      subject: { reference: `Patient/${prescription.patientId}` },
      requester: { reference: `Practitioner/${prescription.prescriberId}` },
      dosageInstruction: [{
        text: prescription.sigText,
      }],
      dispenseRequest: {
        numberOfRepeatsAllowed: prescription.refillsAuthorized,
        quantity: {
          value: prescription.quantityPrescribed,
          unit: prescription.rxData?.quantityUnit || 'EA',
        },
        expectedSupplyDuration: {
          value: prescription.daysSupply,
          unit: 'days',
          system: 'http://unitsofmeasure.org',
          code: 'd',
        },
      },
    };
  }
}
```

**Testing:**
- Unit: Mapper produces valid FHIR R4 MedicationRequest JSON
- Unit: Status mapping: prescription "received" -> FHIR "active", "cancelled" -> "cancelled"
- Integration: GET /fhir/MedicationRequest/:id returns valid FHIR resource
- Integration: GET /fhir/MedicationDispense?patient=:id returns all dispensings for patient
- Conformance: Resources pass FHIR validator (hapi-fhir-validator or fhir.js validation)
- Conformance: US Core profile requirements met for mandatory elements

### Task 5.2: SMART on FHIR Authorization

**What:** Implement SMART on FHIR v2.2.0 launch protocol for third-party EHR app authorization, including EHR launch and standalone launch flows.

**Design:**

```typescript
// apps/api/src/modules/fhir/smart/smart-auth.controller.ts
@Controller('fhir/.well-known')
export class SmartConfigController {
  @Get('smart-configuration')
  getSmartConfiguration(): SmartConfiguration {
    return {
      authorization_endpoint: `${this.baseUrl}/auth/authorize`,
      token_endpoint: `${this.baseUrl}/auth/token`,
      capabilities: [
        'launch-ehr',
        'launch-standalone',
        'client-public',
        'client-confidential-symmetric',
        'sso-openid-connect',
        'permission-patient',
        'permission-user',
      ],
      scopes_supported: [
        'openid', 'fhirUser',
        'patient/MedicationRequest.read',
        'patient/MedicationDispense.read',
        'patient/Patient.read',
        'user/MedicationRequest.read',
        'user/MedicationRequest.write',
      ],
    };
  }
}
```

**Testing:**
- Integration: /.well-known/smart-configuration returns valid SMART configuration
- Integration: OAuth 2.0 authorization code flow with PKCE completes successfully
- Integration: Access token with scope patient/MedicationRequest.read can read but not write
- Security: Tokens without required scope get 403 on protected endpoints
- Conformance: SMART launch sequence compatible with SMART on FHIR test suite

### Task 5.3: EHR Connectivity Layer

**What:** Build inbound/outbound HL7 v2 message processing for pharmacy orders from hospital EHRs (Epic, Cerner) and a FHIR subscription mechanism for medication updates.

**Design:**

```typescript
// apps/api/src/modules/integrations/hl7v2/parser.ts
// Parse HL7 v2 OMP^O09 (Pharmacy/Treatment Order) messages
// Parse HL7 v2 RDE^O11 (Pharmacy/Treatment Encoded Order) messages
// Generate HL7 v2 RDS^O13 (Pharmacy/Treatment Dispense) response messages
```

**Testing:**
- Unit: HL7 v2 OMP^O09 pharmacy order parsed to internal prescription format
- Integration: Inbound HL7 v2 message creates prescription in queue
- Integration: Outbound RDS^O13 sent when medication dispensed

### Definition of Done -- Phase 5

- [ ] FHIR R4 endpoints for MedicationRequest, MedicationDispense, Patient, Medication
- [ ] US Core profile conformance verified via FHIR validator
- [ ] SMART on FHIR v2.2.0 authorization with EHR launch and standalone launch
- [ ] HL7 v2 pharmacy order ingest (OMP^O09, RDE^O11) and dispense notification (RDS^O13)
- [ ] FHIR CapabilityStatement published at /fhir/metadata
- [ ] 80%+ coverage on FHIR mappers and SMART auth flow

---

## Phase 6: Clinical Services & DSCSA Compliance

**Goal:** Add clinical service documentation (immunizations, MTM, point-of-care testing) and implement DSCSA drug serialization verification at receiving.

**Duration:** 4-5 weeks

**Dependencies:** Phase 4 complete

### Task 6.1: Immunization Documentation & Registry Reporting

**What:** Build immunization administration documentation with CVX coding, VIS tracking, and state immunization registry reporting.

**Design:**

```typescript
// apps/api/src/modules/clinical-services/immunization.service.ts
@Injectable()
export class ImmunizationService {
  async document(dto: ImmunizationDto): Promise<ClinicalService> {
    const service = this.clinicalServiceRepo.create({
      locationId: dto.locationId,
      patientId: dto.patientId,
      pharmacistId: dto.pharmacistId,
      serviceType: 'immunization',
      serviceData: {
        vaccineName: dto.vaccineName,
        cvxCode: dto.cvxCode,
        ndc: dto.vaccineNdc,
        lotNumber: dto.lotNumber,
        expirationDate: dto.expirationDate,
        doseNumber: dto.doseNumber,
        doseAmount: dto.doseAmount,
        route: dto.route,
        site: dto.administrationSite,
        visDate: dto.visDate,
        consentObtained: dto.consentObtained,
        adverseReaction: dto.adverseReaction,
      },
      billingCode: dto.billingCode,
    });

    const saved = await this.clinicalServiceRepo.save(service);

    // Queue state registry report
    await this.registryQueue.add('immunization', {
      serviceId: saved.id,
      stateCode: dto.stateCode,
    });

    return saved;
  }
}
```

**Testing:**
- Unit: Immunization documentation stores all required fields including CVX code, lot, and VIS date
- Unit: Missing consent field is rejected
- Integration: Registry reporting job queued on successful documentation
- Integration: Immunization appears in patient clinical services history

### Task 6.2: MTM & Point-of-Care Testing

**What:** Document medication therapy management visits and CLIA-waived point-of-care test results. Support variable documentation schemas via JSONB service_data.

**Testing:**
- Unit: MTM documentation captures medications reviewed, drug therapy problems, and follow-up date
- Unit: POCT documentation captures test type, result, and reference range
- Integration: Billing code recorded for clinical service reimbursement

### Task 6.3: DSCSA Verification at Receiving

**What:** Implement GS1 barcode scanning and serial number verification at drug receiving to comply with DSCSA requirements.

**Design:**

```typescript
// apps/api/src/modules/inventory/dscsa-verification.service.ts
@Injectable()
export class DscsaVerificationService {
  async verifyAtReceiving(dto: DscsaVerifyDto): Promise<VerificationResult> {
    // 1. Parse GS1 DataMatrix barcode
    const gs1Data = this.gs1Parser.parse(dto.barcodeData);
    // gs1Data: { gtin: '00300930710013', serialNumber: 'SER-001', lotNumber: 'LOT20260101', expiry: '2027-12-31' }

    // 2. Verify with manufacturer (VRS - Verification Router Service)
    const verification = await this.vrsClient.verify({
      gtin: gs1Data.gtin,
      serialNumber: gs1Data.serialNumber,
      lotNumber: gs1Data.lotNumber,
    });

    // 3. Record verification in inventory lot_data
    await this.inventoryService.addVerifiedLot(dto.locationId, gs1Data, verification);

    return {
      verified: verification.verified,
      gtin: gs1Data.gtin,
      serialNumber: gs1Data.serialNumber,
      lotNumber: gs1Data.lotNumber,
    };
  }
}
```

**Testing:**
- Unit: GS1 DataMatrix barcode parsed correctly to GTIN, serial, lot, expiry
- Unit: Verification failure prevents inventory receipt
- Integration: Verified lot added to inventory with DSCSA metadata

### Definition of Done -- Phase 6

- [ ] Immunization documentation with CVX coding and state registry reporting
- [ ] MTM visit documentation with drug therapy problem tracking
- [ ] POCT result documentation
- [ ] GS1 barcode scanning and DSCSA serial number verification at receiving
- [ ] Verified products tracked with GTIN and serial in inventory JSONB
- [ ] Clinical services visible in patient profile
- [ ] 80%+ coverage on clinical services and DSCSA modules

---

## Phase 7: AI-Enhanced DUR & Adherence Prediction

**Goal:** Deploy the AI/ML microservices for enhanced drug interaction prediction (graph neural networks) and patient adherence risk scoring. Build the graph layer for drug interaction knowledge.

**Duration:** 6-7 weeks

**Dependencies:** Phase 3 complete (can run in parallel with Phases 4-6)

### Task 7.1: Drug Interaction Knowledge Graph

**What:** Populate the graph_nodes and graph_edges tables with drug, ingredient, drug class, and pathway nodes. Load interaction edges from DrugBank. Enable graph-based DUR queries.

**Design:**

```typescript
// apps/api/src/graph/graph-loader.service.ts
@Injectable()
export class GraphLoaderService {
  async loadFromDrugBank(): Promise<LoadResult> {
    // 1. Create drug nodes from local drugs table
    // 2. Create ingredient nodes from RxNorm related info
    // 3. Create drug_class nodes from ATC classification
    // 4. Create CYP pathway nodes (CYP2D6, CYP3A4, etc.)
    // 5. Create interaction edges from DrugBank DDI data
    // 6. Create metabolized_by edges linking drugs to CYP enzymes
    // 7. Create contains edges linking drugs to ingredients
    // 8. Create belongs_to_class edges
  }
}

// Graph-based interaction check (replaces or augments rule-based DUR)
@Injectable()
export class GraphDurService {
  async checkInteractionsViaGraph(
    newDrugRxcui: string,
    patientId: string,
  ): Promise<GraphInteraction[]> {
    // Query graph_edges for interacts_with edges between new drug
    // and all drugs the patient is currently_taking
    // Also check multi-hop: Drug -> metabolized_by -> CYP3A4 <- metabolized_by <- other drug
    return this.dataSource.query(`
      WITH patient_drugs AS (
        SELECT ge.target_id AS drug_node_id
        FROM graph_edges ge
        JOIN graph_nodes gn ON gn.id = ge.source_id
        WHERE gn.external_id = $1 AND gn.external_system = 'patient'
          AND ge.edge_type = 'currently_taking' AND ge.is_active = TRUE
      )
      SELECT gn.name, ge.properties->>'severity' AS severity,
             ge.properties->>'clinical_effect' AS effect,
             ge.properties->>'management' AS management,
             (ge.properties->>'ai_predicted')::boolean AS ai_predicted
      FROM graph_edges ge
      JOIN graph_nodes new_drug ON new_drug.external_id = $2
        AND new_drug.external_system = 'rxnorm'
      JOIN patient_drugs pd ON pd.drug_node_id = ge.target_id
      JOIN graph_nodes gn ON gn.id = pd.drug_node_id
      WHERE ge.source_id = new_drug.id
        AND ge.edge_type = 'interacts_with'
        AND ge.is_active = TRUE
    `, [patientId, newDrugRxcui]);
  }
}
```

**Testing:**
- Unit: Graph loader creates correct node and edge counts from test DrugBank data
- Unit: Graph DUR finds known Lisinopril + Potassium interaction
- Unit: Multi-hop CYP pathway query finds drugs competing for CYP3A4
- Integration: Graph DUR returns results in under 200ms for patient with 15 medications
- Data: Verify 10,000+ drug nodes and 50,000+ interaction edges loaded correctly

### Task 7.2: AI Drug-Drug Interaction Prediction

**What:** Train and deploy a graph neural network (GNN) model to predict novel drug-drug interactions not in the rule database.

**Design:**

```python
# apps/ai/src/ddi/model.py
import torch
from torch_geometric.nn import GATConv

class DDIPredictionModel(torch.nn.Module):
    """Graph Attention Network for DDI prediction."""

    def __init__(self, node_features: int, hidden_dim: int = 128):
        super().__init__()
        self.conv1 = GATConv(node_features, hidden_dim, heads=4)
        self.conv2 = GATConv(hidden_dim * 4, hidden_dim, heads=1)
        self.classifier = torch.nn.Sequential(
            torch.nn.Linear(hidden_dim * 2, 64),
            torch.nn.ReLU(),
            torch.nn.Linear(64, 4),  # minor, moderate, major, contraindicated
        )

    def forward(self, x, edge_index, drug_a_idx, drug_b_idx):
        h = self.conv1(x, edge_index).relu()
        h = self.conv2(h, edge_index)
        # Concatenate embeddings of drug pair
        pair_embed = torch.cat([h[drug_a_idx], h[drug_b_idx]], dim=-1)
        return self.classifier(pair_embed)

# apps/ai/src/ddi/server.py (FastAPI)
@app.post("/predict-interaction")
async def predict_interaction(request: DDIPredictionRequest):
    """Predict interaction between two drugs using GNN model."""
    prediction = model.predict(request.drug_a_rxcui, request.drug_b_rxcui)
    return {
        "interaction_predicted": prediction.has_interaction,
        "severity": prediction.severity,
        "confidence": prediction.confidence,
        "model_version": MODEL_VERSION,
    }
```

**Testing:**
- Unit: GNN model forward pass produces valid 4-class output
- Unit: Model achieves >85% AUROC on held-out test set of known interactions
- Integration: Prediction API returns response in under 100ms
- Integration: Novel interaction prediction integrated into DUR workflow as "ai_predicted" alert type
- Validation: Clinical pharmacist review of top 50 AI-predicted interactions for clinical plausibility

### Task 7.3: Adherence Risk Scoring

**What:** Build a machine learning model that predicts patient non-adherence risk based on refill history, demographics, medication complexity, and diagnosis data. Surface risk scores in the pharmacist workflow.

**Design:**

```python
# apps/ai/src/adherence/model.py
import xgboost as xgb

class AdherenceRiskModel:
    """XGBoost model predicting 30-day non-adherence probability."""

    features = [
        'days_since_last_fill',
        'historical_pdc',           # Proportion of Days Covered
        'total_active_medications',
        'new_medication_flag',
        'age',
        'controlled_substance_flag',
        'refill_count_last_6mo',
        'missed_refills_last_6mo',
        'days_supply_consistency',
    ]

    def predict(self, patient_features: dict) -> AdherencePrediction:
        X = self.prepare_features(patient_features)
        proba = self.model.predict_proba(X)[0][1]  # P(non-adherent)
        return AdherencePrediction(
            risk_score=proba,
            risk_level='high' if proba > 0.7 else 'medium' if proba > 0.4 else 'low',
            contributing_factors=self.explain(X),
        )
```

**Testing:**
- Unit: Model produces risk score between 0.0 and 1.0
- Unit: Patient with 3 missed refills in 6 months scores as "high" risk
- Unit: Feature importance identifies top 3 contributing factors
- Integration: Risk scores stored in ai_predictions table
- Integration: High-risk patients flagged in pharmacist queue with proactive outreach recommendation
- Validation: Model achieves >75% precision on identifying patients who miss next refill

### Definition of Done -- Phase 7

- [ ] Drug interaction knowledge graph populated with 10,000+ drug nodes and 50,000+ interaction edges
- [ ] Graph-based DUR queries operational with <200ms latency
- [ ] GNN DDI prediction model deployed as FastAPI service
- [ ] AI-predicted interactions displayed in DUR workflow as "ai_predicted" type with confidence score
- [ ] Adherence risk scoring model deployed and scoring all active patients nightly
- [ ] High-risk patients visible in pharmacist dashboard with outreach recommendations
- [ ] AI model versioning and performance monitoring in place
- [ ] 80%+ coverage on graph service and AI integration code

---

## Phase 8: Prior Authorization & Real-Time Benefit Check

**Goal:** Implement electronic prior authorization workflow (NCPDP SCRIPT ePA and FHIR Da Vinci PAS) and real-time benefit check integration for formulary and patient cost lookup.

**Duration:** 5-6 weeks

**Dependencies:** Phases 3 and 5 complete

### Task 8.1: Electronic Prior Authorization

**What:** Build the PA workflow: initiate PA from rejected claim, populate PA form (manually or via AI extraction), submit via NCPDP SCRIPT ePA or FHIR Da Vinci PAS, and track status.

**Design:**

```typescript
// apps/api/src/modules/prior-auth/prior-auth.service.ts
@Injectable()
export class PriorAuthService {
  async initiateFromRejection(claimId: string): Promise<PriorAuthorization> {
    const claim = await this.claimRepo.findOneOrFail({
      where: { id: claimId },
      relations: ['dispensing', 'dispensing.prescription', 'dispensing.prescription.patient'],
    });

    // Check if reject code indicates PA required (code 75)
    if (!claim.rejectCodes?.includes('75')) {
      throw new BadRequestException('Claim rejection does not require prior authorization');
    }

    const pa = this.paRepo.create({
      prescriptionId: claim.dispensing.prescriptionId,
      patientId: claim.dispensing.prescription.patientId,
      status: 'initiated',
      submissionMethod: null, // Set when submitted
      paData: {
        originatingClaimId: claimId,
        rejectCodes: claim.rejectCodes,
        payerBin: claim.binNumber,
      },
    });

    return this.paRepo.save(pa);
  }

  async submit(paId: string, method: 'ncpdp_script_epa' | 'fhir_pas'): Promise<PriorAuthorization> {
    const pa = await this.paRepo.findOneOrFail({ where: { id: paId } });

    if (method === 'fhir_pas') {
      const claimResource = this.daVinciPasMapper.toClaim(pa);
      const response = await this.fhirClient.create(claimResource);
      pa.paData = { ...pa.paData, fhirClaimId: response.id };
    } else {
      // Submit via NCPDP SCRIPT ePA transaction
      await this.ncpdpScriptService.submitEpa(pa);
    }

    pa.status = 'submitted';
    pa.submissionMethod = method;
    pa.submittedAt = new Date();
    return this.paRepo.save(pa);
  }
}
```

**Testing:**
- Unit: PA initiated from claim with reject code 75
- Unit: PA not initiated from claim without reject code 75
- Unit: FHIR Da Vinci PAS Claim resource correctly structured
- Integration: PA lifecycle: initiate -> submit -> pended -> approved/denied
- Integration: Approved PA enables successful claim resubmission

### Task 8.2: Real-Time Benefit Check (RTBC)

**What:** Integrate real-time prescription benefit lookup to surface formulary status, patient cost, and therapeutic alternatives at prescription entry time.

**Design:**

```typescript
// apps/api/src/modules/integrations/rtbc/rtbc.service.ts
@Injectable()
export class RealTimeBenefitCheckService {
  async checkBenefit(
    patientInsurance: PatientInsurance,
    drugNdc: string,
    quantity: number,
    daysSupply: number,
  ): Promise<BenefitCheckResult> {
    // Call RTPB endpoint (Surescripts or payer-specific)
    const response = await this.rtpbClient.check({
      bin: patientInsurance.bin,
      pcn: patientInsurance.pcn,
      groupNumber: patientInsurance.groupNumber,
      memberId: patientInsurance.memberId,
      ndc: drugNdc,
      quantity,
      daysSupply,
    });

    return {
      formularyStatus: response.formularyStatus, // 'on_formulary', 'non_formulary', 'prior_auth_required'
      patientCopay: response.patientPayAmount,
      planPays: response.planPayAmount,
      alternatives: response.alternatives?.map(a => ({
        drugName: a.drugDescription,
        ndc: a.ndc,
        patientCopay: a.patientPayAmount,
        formularyStatus: a.formularyStatus,
      })),
    };
  }
}
```

**Testing:**
- Unit: RTBC request correctly formatted per NCPDP RTPB standard
- Unit: Response with alternatives correctly parsed
- Integration: RTBC results displayed at prescription entry before dispensing begins
- Integration: Formulary alternatives shown when prescribed drug is non-formulary

### Definition of Done -- Phase 8

- [ ] Prior authorization workflow: initiate, populate, submit, track status
- [ ] PA submission via NCPDP SCRIPT ePA and FHIR Da Vinci PAS
- [ ] Real-time benefit check at prescription entry showing copay and formulary status
- [ ] Therapeutic alternatives surfaced when drug is non-formulary
- [ ] PA status tracked with decision dates and expiration
- [ ] 80%+ coverage on PA and RTBC modules

---

## Phase 9: AI Inventory Forecasting & Drug Shortage Intelligence

**Goal:** Deploy AI-powered demand forecasting for inventory optimization, incorporating drug shortage alerts and seasonal patterns. Integrate openFDA shortage data.

**Duration:** 4-5 weeks

**Dependencies:** Phase 4 complete, Phase 7 AI infrastructure available

### Task 9.1: Demand Forecasting Model

**What:** Train a time-series forecasting model on historical dispensing data to predict daily/weekly demand per drug per location.

**Design:**

```python
# apps/ai/src/inventory-forecast/model.py
from prophet import Prophet
import pandas as pd

class DemandForecastModel:
    """Prophet-based demand forecasting per drug-location."""

    def train(self, dispensing_history: pd.DataFrame):
        """Train on historical dispensing volume by day."""
        self.model = Prophet(
            yearly_seasonality=True,
            weekly_seasonality=True,
            changepoint_prior_scale=0.05,
        )
        # Add regressors: drug shortage alerts, formulary changes
        self.model.add_regressor('shortage_alert')
        self.model.add_regressor('formulary_change')
        self.model.fit(dispensing_history)

    def forecast(self, days_ahead: int = 90) -> pd.DataFrame:
        future = self.model.make_future_dataframe(periods=days_ahead)
        forecast = self.model.predict(future)
        return forecast[['ds', 'yhat', 'yhat_lower', 'yhat_upper']]
```

**Testing:**
- Unit: Model produces forecasts for 90-day horizon
- Unit: Forecast includes confidence intervals
- Integration: Forecast results stored in inventory forecast_data JSONB
- Integration: Recommended order quantities calculated from forecast + lead time + safety stock
- Validation: Mean absolute percentage error (MAPE) < 25% on held-out test data

### Task 9.2: Drug Shortage Intelligence

**What:** Integrate openFDA drug shortage API to detect shortage alerts and factor them into inventory decisions.

**Testing:**
- Unit: openFDA shortage API response parsed correctly
- Integration: Shortage alert triggers increase in safety stock for affected drugs
- Integration: Shortage alert visible in inventory dashboard with alternative drug suggestions

### Definition of Done -- Phase 9

- [ ] Demand forecasting model deployed and producing 90-day forecasts per drug-location
- [ ] Forecasts updated nightly from dispensing history
- [ ] Drug shortage alerts integrated from openFDA
- [ ] Recommended reorder quantities incorporate forecast + shortage data
- [ ] Inventory dashboard shows predicted stockout dates
- [ ] 80%+ coverage on forecast integration code

---

## Phase 10: Analytics & Reporting

**Goal:** Build operational analytics dashboards for pharmacy performance, financial reporting, clinical metrics, and regulatory compliance reporting.

**Duration:** 4-5 weeks

**Dependencies:** Phases 3-4 complete

### Task 10.1: Pharmacy Performance Dashboard

**What:** Build KPI dashboard showing prescriptions filled, revenue, claim metrics, average wait time, and clinical service counts. Filterable by location and date range.

**Design:**

```typescript
// apps/api/src/modules/reports/analytics.service.ts
@Injectable()
export class AnalyticsService {
  async getDashboardMetrics(locationId: string, dateRange: DateRange): Promise<DashboardMetrics> {
    const [rxCount, revenue, avgWait, claimMetrics, clinicalServices] = await Promise.all([
      this.dispensingRepo.count({ where: { locationId, status: 'picked_up', createdAt: Between(dateRange.start, dateRange.end) } }),
      this.claimRepo.createQueryBuilder('c').select('SUM(c.total_paid)', 'total').where({ status: 'paid' }).getRawOne(),
      this.calculateAvgWaitTime(locationId, dateRange),
      this.getClaimMetrics(locationId, dateRange),
      this.clinicalServiceRepo.count({ where: { locationId, createdAt: Between(dateRange.start, dateRange.end) } }),
    ]);
    return { rxCount, revenue, avgWait, claimMetrics, clinicalServices };
  }
}
```

**Testing:**
- Unit: Metrics calculations produce correct totals from test data
- Integration: Dashboard loads in under 2 seconds with 30 days of data
- Integration: Location filter correctly scopes all metrics

### Task 10.2: Regulatory Compliance Reports

**What:** Generate HIPAA access reports, controlled substance reports, and PDMP submission summaries.

**Testing:**
- Unit: HIPAA access report includes all PHI access events for date range
- Unit: Controlled substance report shows receipts, dispensings, destructions, and current balance
- Integration: Reports exportable as CSV and PDF

### Definition of Done -- Phase 10

- [ ] KPI dashboard with Rx volume, revenue, wait times, claim rates, clinical services
- [ ] Financial reports: revenue by payer, reimbursement analysis, copay collections
- [ ] HIPAA access report and controlled substance report generation
- [ ] Reports filterable by location, date range, drug class
- [ ] Export to CSV and PDF
- [ ] 80%+ coverage on analytics service

---

## Phase 11: Multi-Location & Chain Features

**Goal:** Enable chain pharmacy operations: multi-location management, cross-location inventory transfers, centralized analytics, and prescription transfer between locations.

**Duration:** 4-5 weeks

**Dependencies:** Phases 1-4 complete

### Task 11.1: Multi-Location Management

**What:** Build chain-level administration: centralized user management, location groups, shared formulary, and organization-wide settings.

**Testing:**
- Unit: Organization admin can manage users across all locations
- Unit: Location-level settings override organization-level defaults
- Integration: New location onboarding workflow creates location with inherited settings

### Task 11.2: Cross-Location Inventory Transfer

**What:** Enable inventory transfers between locations within the same organization, with controlled substance transfer documentation.

**Testing:**
- Unit: Transfer creates outbound transaction at source and inbound at destination
- Unit: Controlled substance transfer requires witness documentation at both ends
- Integration: Transfer completes atomically -- no partial transfer state

### Task 11.3: Prescription Transfer

**What:** Implement prescription transfer-out and transfer-in between locations (intra-org) and between pharmacies (inter-org via NCPDP SCRIPT TRNSRX).

**Testing:**
- Unit: Transfer-out marks prescription as "transferred_out" at source
- Unit: Transfer-in creates new prescription at destination with origin "transfer_in"
- Integration: NCPDP SCRIPT TRNSRX message generated for inter-pharmacy transfers

### Definition of Done -- Phase 11

- [ ] Multi-location organization management with centralized admin
- [ ] Cross-location inventory transfer with CS documentation
- [ ] Prescription transfer between locations (intra-org and inter-org)
- [ ] Chain-level analytics dashboard aggregating all locations
- [ ] 80%+ coverage on multi-location modules

---

## Phase 12: MCP Server & AI Agent Platform

**Goal:** Expose pharmacy system capabilities as an MCP (Model Context Protocol) server, enabling AI agents to query patient data, check formularies, and automate prior authorization. This is the primary AI-native differentiator.

**Duration:** 5-6 weeks

**Dependencies:** Phases 7-8 complete

### Task 12.1: MCP Server Implementation

**What:** Build an MCP server that exposes pharmacy data and operations as tools for AI agents: patient medication lookup, drug interaction check, formulary check, and PA initiation.

**Design:**

```typescript
// apps/api/src/mcp/pharmacy-mcp-server.ts
import { McpServer } from '@modelcontextprotocol/sdk/server';

const server = new McpServer({
  name: 'pharmacy-management',
  version: '1.0.0',
});

server.tool(
  'check_drug_interactions',
  'Check drug-drug interactions for a medication against patient current medications',
  {
    patientId: z.string().uuid(),
    drugRxcui: z.string(),
  },
  async ({ patientId, drugRxcui }) => {
    const interactions = await graphDurService.checkInteractionsViaGraph(drugRxcui, patientId);
    return {
      content: [{
        type: 'text',
        text: JSON.stringify(interactions, null, 2),
      }],
    };
  },
);

server.tool(
  'get_patient_medications',
  'Retrieve current active medications for a patient',
  { patientId: z.string().uuid() },
  async ({ patientId }) => {
    const meds = await prescriptionService.getActiveMedications(patientId);
    return { content: [{ type: 'text', text: JSON.stringify(meds, null, 2) }] };
  },
);

server.tool(
  'check_formulary',
  'Check if a drug is on formulary for patient insurance and get alternatives',
  {
    patientId: z.string().uuid(),
    drugNdc: z.string(),
  },
  async ({ patientId, drugNdc }) => {
    const result = await rtbcService.checkBenefitForPatient(patientId, drugNdc);
    return { content: [{ type: 'text', text: JSON.stringify(result, null, 2) }] };
  },
);

server.tool(
  'initiate_prior_auth',
  'Start a prior authorization request for a prescription',
  {
    prescriptionId: z.string().uuid(),
    clinicalJustification: z.string(),
  },
  async ({ prescriptionId, clinicalJustification }) => {
    const pa = await priorAuthService.initiateWithAI(prescriptionId, clinicalJustification);
    return { content: [{ type: 'text', text: JSON.stringify(pa, null, 2) }] };
  },
);
```

**Testing:**
- Unit: Each MCP tool returns correctly formatted responses
- Unit: Tools enforce RBAC -- unauthenticated agents cannot access patient data
- Integration: AI agent can retrieve patient medications, check interactions, and initiate PA in sequence
- Security: PHI access via MCP tools generates audit log entries
- Performance: Tool responses under 500ms for standard queries

### Task 12.2: Autonomous PA Agent

**What:** Build an AI agent that extracts clinical data from patient records, completes payer-specific PA forms, and submits PA requests with minimal pharmacist intervention.

**Design:**

```python
# apps/ai/src/pa-agent/agent.py
class PriorAuthAgent:
    """Autonomous agent for prior authorization completion and submission."""

    async def process(self, prescription_id: str, reject_reason: str):
        # 1. Retrieve patient clinical data via MCP
        patient_meds = await self.mcp_client.call_tool('get_patient_medications', {...})
        # 2. Extract diagnosis codes, lab results, failed therapies
        clinical_data = self.extract_clinical_justification(patient_meds, reject_reason)
        # 3. Complete payer-specific PA form
        pa_form = self.complete_pa_form(clinical_data)
        # 4. Submit via MCP
        result = await self.mcp_client.call_tool('initiate_prior_auth', {...})
        return result
```

**Testing:**
- Unit: Clinical data extraction correctly identifies diagnosis codes and failed therapies
- Integration: Autonomous PA reduces average PA processing time by >50% vs manual
- Validation: Pharmacist review step before final submission for safety

### Definition of Done -- Phase 12

- [ ] MCP server exposes 6+ pharmacy tools (medications, interactions, formulary, PA, inventory, adherence)
- [ ] AI agents can interact with pharmacy data via MCP protocol
- [ ] Autonomous PA agent processes PA requests with clinical data extraction
- [ ] All MCP access generates HIPAA audit log entries
- [ ] MCP server documented with tool descriptions and example payloads
- [ ] 80%+ coverage on MCP server and PA agent integration code

---

## Summary

| Phase | Duration | Key Deliverable |
|-------|----------|-----------------|
| 1. Foundation & Security | 4-5 weeks | HIPAA-compliant platform with auth, RBAC, audit |
| 2. Drug Data & Rx Intake | 5-6 weeks | Drug database, prescription intake (NCPDP SCRIPT), queue |
| 3. Dispensing & Claims | 6-7 weeks | Complete dispensing workflow, DUR, NCPDP D.0 claims |
| 4. Inventory & Controlled Substances | 5-6 weeks | Inventory tracking, DEA CS logging, PDMP |
| 5. FHIR & EHR Integration | 5-6 weeks | FHIR R4 API, SMART on FHIR, HL7 v2 |
| 6. Clinical Services & DSCSA | 4-5 weeks | Immunizations, MTM, DSCSA verification |
| 7. AI-Enhanced DUR & Adherence | 6-7 weeks | GNN DDI prediction, adherence scoring, knowledge graph |
| 8. Prior Auth & RTBC | 5-6 weeks | Electronic PA (ePA + Da Vinci PAS), benefit check |
| 9. AI Inventory Forecasting | 4-5 weeks | Demand forecasting, drug shortage intelligence |
| 10. Analytics & Reporting | 4-5 weeks | KPI dashboards, compliance reports |
| 11. Multi-Location & Chain | 4-5 weeks | Chain management, inventory transfer, Rx transfer |
| 12. MCP Server & AI Agents | 5-6 weeks | MCP pharmacy tools, autonomous PA agent |
| **Total** | **~58-68 weeks** | **Full AI-native pharmacy management platform** |

**MVP (Phases 1-4):** ~20-24 weeks. Delivers a working pharmacy management system with prescription intake, dispensing, claims, inventory, and controlled substance management -- enough to operate a basic independent pharmacy.

**Regulatory Milestones:**
- NCPDP Version F6 readiness: Phase 7 (ahead of Feb 2028 mandate)
- DSCSA compliance: Phase 6 (meets Nov 2026 deadline for small dispensers)
- CMS Prior Auth mandate: Phase 8 (ahead of Oct 2027 deadline)
