## Software Requirements Specification (SRS)

---

## Bharat Open Asset and Statutory Works System (BOAnSWS)

**Document Version:** 1.0

**Target Domain:** Indian Public Works and Infrastructure (CPWD, MES, Indian Railways, NHAI, State PWDs, Public Sector Undertakings)

**Core Design Ethos:** Single-Asset Truth, Zero-Training Statutory Register Parity, Native Open Data Sovereignty, Instrument-Driven Field Capture, and Frictionless Authentic Sign-Off.

---

## 1. Purpose, Scope and Strategic Context

### 1.1 System Purpose

The **Bharat Open Asset and Statutory Works System (BOAS-WS)** is an open-source, database-centric engineering and construction management platform designed for Indian public sector infrastructure execution. It unifies asset geometry, engineering attributes, survey/instrument measurements, statutory registers, code compliance rules, and delegated approval workflows into one sovereign system of record—without foreign commercial lock-in or imported jargon.

### 1.2 Why This System Is Required

* **Eliminating Recurring Foreign Licensing and Retraining Drain:** Commercial platforms impose high recurring subscription costs, workstation demands, and foreign contract assumptions while requiring costly retraining and coordinator layers. Transitioning to an open, register-familiar stack avoids recurring foreign license outflow and keeps engineering capability inside India's public and domestic ecosystem.
* **Preserving Statutory Governance:** Public works in India operate under established manuals, General Conditions of Contract (GCC), MES IAFW-2249, Indian Railways Engineering Code, State PWD codes, Bureau of Indian Standards (IS Codes), and the National Building Code (NBC). Software must serve statutory governance rather than forcing engineers to abandon proven registers.
* **Respecting Domain Expertise:** Experienced engineers from Junior Engineer (JE) to Chief Engineer (CE) and Proof Consultants must work immediately in familiar formats and plain Indian engineering terms.

### 1.3 Scope Boundaries

* **In Scope:** Single unified asset representation; discipline-filtered views (**Civil / Structure**, **Architecture**, **Services**); statutory registers (**MB**, **p-MB**, **BBS**, **RA Bills**, **Deviation Statement**, **Site Order Book**, **GFC Drawing Register**, **Sample / Approved Make Register**); direct **Total Station** / survey instrument ingestion (and optional SCADA feeds); **DSR / SSR** quantity/rate linkage; **IS / NBC** rule validation; threshold-based impact alerts with SLAs; **mobile and email OTP** sign-off; and Central Vigilance Commission (CVC) / CAG-ready audit logs.
* **Out of Scope (v1):** Federated multi-file model stitching as a primary workflow; forcing external jargon (`MEP`, `BCF`, `IDS`, `e-` prefixes) into user-facing UIs; scanned signature images as authentication; frustrating visual puzzles/captchas; and waiting on external standards roadmaps before establishing the native open schema.

---

## 2. User Roles, Terminology and Delegated Authority

### 2.1 Plain Engineering Terminology Rules

* Use **Services** (not `MEP`) across all views, disciplines, registers, and workflows.
* Use **MB** for the digital Measurement Book and **p-MB** for Paper Measurement Book entries—do not invent `e-` prefixes for computerized registers.
* Use **GFC (Good for Construction)** for construction-approved drawings/models.
* Avoid alien Western terms in UI copy, menus, and audit reports.

### 2.2 Statutory Hierarchy and Workflow Mapping

| Statutory / External Concept | Native System Term | Primary Actors and Responsibilities |
| --- | --- | --- |
| **Contractor Submission** | **Sample / Make Approval and Specification Check** | Contractor submits sample, test report, or brand make; **JE / AE** checks against NIT/CPWD/MES/IS specs; **EE / SE** approves per delegated powers. |
| **Site / Drawing Query** | **Technical Query / Site Clarification** | Raised by **Contractor** or **JE** on site conditions or drawing/design ambiguities; routed via **AE / EE** to **Design Wing / Proof Consultant** with SLA tracking. |
| **Scope / Rate Change** | **Deviation Order / Extra Item (EI) / Substituted Item (SI)** | Governed by GCC / IAFW-2249 / Railway / PWD rules; requires justification, rate analysis (**DSR / SSR** or market rate), and prior sanction by competent authority (**EE / SE / CE**). |
| **Conflict / Rule Breach** | **Design Coordination Note / Technical Non-Compliance** | Flags geometric overlaps, **Services** conflicts, **IS / NBC** rule breaches, or site execution mismatches tied to responsible discipline and officer. |
| **Construction Release** | **GFC (Good for Construction)** | Released only after design vetting / **Proof Consultant** check and authorized sign-off; only **GFC** revisions govern field execution and **MB** verification. |
| **Progress Billing** | **RA Bill (Running Account Bill) and Final Bill** | Derived from verified **MB** entries, checked/test-checked per delegation norms, and validated against **Deviation Statements** before payment release. |

### 2.3 Role-Based Access and Micro-Skilling Requirements

* **Contractor:** Submit samples/makes, acknowledge **Site Order Book** entries, raise **Technical Queries**, respond to site/coordination notes via thin web/mobile views, and view bill status.
* **Junior Engineer (JE):** Ingest **Total Station** / survey data into **MB**, log **p-MB** references where applicable, issue **Site Order Book** instructions, verify **BBS** and sample compliance, raise **Technical Queries**, and prepare draft **RA Bills**.
* **Assistant Engineer (AE):** Verify field measurements, **BBS**, and **Sample / Approved Make Register** compliance; check draft **RA Bills** and **Deviation Statements**; forward with sign-off.
* **Executive Engineer (EE):** Perform mandatory percentage test-checks on **MB** entries, sanction deviations within divisional financial/technical limits, and escalate excess deviations or **Extra / Substituted Items**.
* **Superintending Engineer (SE) and Chief Engineer (CE):** Review and sanction higher-value deviations, major scope changes, and technical/policy exceptions under applicable manuals.
* **Proof Consultant / Design Wing:** Vet structural/specialized designs and approve **GFC** releases; respond to escalated **Technical Queries**.
* **Audit / Vigilance Officer (Read-Only):** Inspect immutable ledgers, revision histories, instrument linkages, **Deviation Statements**, and **OTP** approval logs.

---

## 3. Functional Requirements

### 3.1 Single-Asset Model and Discipline Views (FR-01)

* **FR-01.1:** The system shall maintain **one unified asset model** per project/structure in a single database rather than splitting work into separate federated discipline models.
* **FR-01.2:** The system shall provide **discipline-filtered views** (**Civil / Structure**, **Architecture**, **Services**) and role-appropriate parameter/edit scopes over that single asset.
* **FR-01.3:** The system shall preserve spatial hierarchy (site, structure/block, level/storey, zone/chainage, element) and versioned element history.

### 3.2 Native Open Schema and Compatibility Exports (FR-02)

* **FR-02.1:** The system shall use a **native open schema** (relational + spatial/graph structure) as its primary internal representation, independent of commercial vendor formats.
* **FR-02.2:** The system shall support **two representations** derived from the single asset:
1. **Parametric / Active Representation:** Preserves dimensions, relationships, reinforcement rules, schedule links, and instrument bindings during engineering and execution.
2. **Flattened Record Representation:** Produces a parameter-baked snapshot for statutory archival and **IFC4.x** compatibility export.


* **FR-02.3:** The system shall export cleanly to **IFC4.x** (flattened with parameters) for external interoperability and provide an extensible export adapter for **IFC5**-style exchange when required, without relying on lossy forward conversion from flat IFC4.x files back into full parametric models.

### 3.3 Statutory Registers and Billing (FR-03)

* **FR-03.1 — Measurement Book (MB) and Paper MB (p-MB):** Support standard columns (Item/DSR Code, Description, Nos., Length, Breadth, Height/Depth, Quantity, Unit, Rate, Amount, Remarks), live **3D Element Highlight** linking, quantity locking across **RA Bills** to prevent duplicate billing, and explicit **p-MB** tagging for legacy/paper records.
* **FR-03.2 — Site Order Book (SOB):** Sequential numbering, date, location/chainage, linked asset element/note, contractor acknowledgment timestamp, and closure tracking.
* **FR-03.3 — Bar Bending Schedule (BBS):** Member/mark, bar diameter (mm), bend/shape code, cutting length, nos., total length, and unit weight (kg/m), computed from reinforcement elements with manual site overrides for laps, chairs, and wastage.
* **FR-03.4 — Running Account (RA) Bills:** Auto-aggregate verified **MB** quantities against agreement BOQ items, supporting secured advances, advance recoveries, statutory deductions (GST TDS, Income Tax TDS, Labour Cess), price variation, and net payable calculations.
* **FR-03.5 — Deviation Statement:** Track item-wise quantity and cost variances between sanctioned BOQ/agreement and actual/projected work, flag threshold breaches (e.g., statutory deviation limits), and enforce sanction routing before payment.
* **FR-03.6 — GFC Drawing Register:** Track drawing number, revision, discipline, title, receipt/vetting dates, **GFC** approval status/date, and superseded flags; block **MB** billing against unapproved or superseded revisions.
* **FR-03.7 — Sample / Approved Make Register:** Track samples, test certificates, and approved makes mapped to **IS codes** and asset element types.

### 3.4 Instrument-to-MB Capture and Optional SCADA (FR-04)

* **FR-04.1:** The system shall ingest measurement data directly from **Total Stations**, digital survey/levelling instruments, and structured survey files into draft **MB** rows—recording instrument ID, station/setup reference, coordinates/chainage, and timestamp.
* **FR-04.2:** The system shall highlight variances between instrument-measured dimensions/quantities and **GFC** values for **JE / AE** review, minimizing manual typing.
* **FR-04.3:** The system shall support optional **SCADA** telemetry ingestion where available without making SCADA mandatory for operation.

### 3.5 DSR / SSR Mapping and Automated IS / NBC Rule Checks (FR-05)

* **FR-05.1:** Map asset elements and **MB** lines to **DSR** (Delhi Schedule of Rates), **SSR** (State Schedule of Rates), and standard specification codes and units.
* **FR-05.2:** Apply schedule measurement and deduction rules automatically during quantity takeoff, **BBS** generation, and **MB** drafting, with auditable override capability.
* **FR-05.3:** Run automated machine-readable compliance checks for **IS codes** (such as **IS 456** and **IS 800**) and the **National Building Code (NBC)** prior to **GFC** release and upon relevant changes.

### 3.6 Threshold-Based Impact Alerts and SLAs (FR-06)

* **FR-06.1:** Trigger **"Accept or Object"** notifications only when changes cross defined engineering thresholds (e.g., structural grid/member shifts, slab openings, **Services** routing conflicts, or **IS / NBC** rule failures).
* **FR-06.2:** Suppress low-impact routine edits from alert noise while recording them in version history.
* **FR-06.3:** Enforce configurable response SLAs and escalation paths for flagged **Design Coordination Notes** and **Technical Queries**.

### 3.7 Authentic Officer Sign-Off via Mobile and Email OTP (FR-07)

* **FR-07.1:** Require an authenticated user session plus **one-time password (OTP) verification via registered mobile number and official email** for formal sign-offs (e.g., **MB** verification/lock, **RA Bill** forwarding/passing, **Deviation** sanction, **GFC** approval).
* **FR-07.2:** Prohibit scanned signature images as proof of authenticity.
* **FR-07.3:** Avoid frustrating visual/image captchas; protect endpoints via rate limiting, session security, and clean mobile/email OTP verification.
* **FR-07.4:** Architect the authentication/signing interface so DSC, eSign, or hardware security methods can be added in future releases without altering register workflows.

---

## 4. Non-Functional Requirements and Architecture

### 4.1 Recommended Open-Source Reference Stack

* **Database and Spatial Store:** **PostgreSQL** with **PostGIS** for single-asset relational + spatial data, versioning, and transactional integrity.
* **Open Geometry, Extraction and Rule Engine:** **IfcOpenShell** (headless parsing, spatial/quantity extraction, intersection checks, and rule evaluation) paired with **FreeCAD** / **Bonsai** (and optional **Revit** strictly as an IFC-exporting authoring tool).
* **Schedule and Project Tracking:** **OpenProject** (or integrated milestone/work-package layer) linked to **MB** and **RA Bill** progress.
* **Client Tier:** Responsive web and mobile field UIs supporting thin viewing, **Total Station** / survey import, register entry, **OTP** sign-off, and low-bandwidth field operation.

### 4.2 Auditability and CVC Compliance (NFR-01)

* **Append-Only Ledger:** Approved **MB** entries, **RA Bills**, **Deviation Statements**, and **GFC** approvals shall be append-only/versioned; corrections require new version records with reason codes, actor ID, timestamp, and **OTP** verification proof.
* **Full Lineage:** Every billed rupee on an **RA Bill** shall link to **MB** row(s), instrument shot or asset element version, **GFC** drawing revision, **DSR / SSR** rate, applicable **Deviation** sanction, and approval chain timestamps.

### 4.3 Usability, Performance and Deployment (NFR-02)

* **Zero-Training Familiarity:** Engineers familiar with physical/digital registers and Indian public works workflows shall complete core register and review tasks without formal multi-day software courses.
* **Lean Hardware Footprint:** Browser/mobile views shall run smoothly on standard departmental PCs and field tablets without requiring high-end CAD workstations.
* **Data Sovereignty:** Support on-premises or sovereign Indian government cloud hosting with full exportability of native open data and flattened **IFC4.x** snapshots.

---

## 5. Phased Implementation and Rollout Plan

1. **Phase 1 — Parallel Shadow Pilot (Months 1–3):** Deploy on one division/project alongside existing **MB / p-MB** and billing procedures; wire **Total Station** / survey capture into **MB**; configure **SOB**, **GFC Register**, **BBS**, and **Sample / Approved Make Register**; enable **mobile and email OTP** sign-off.
2. **Phase 2 — Register Parity and Automated Rule Gateways (Months 4–6):** Operate **MB**, **BBS**, **Deviation Statement**, and **GFC Register** as primary division registers; enforce automated **IS / NBC** rule checks on **GFC** releases and threshold-based **"Accept or Object"** alerts with SLAs; export flattened **IFC4.x** snapshots as needed.
3. **Phase 3 — RA Bill Integration and CVC Audit Readiness (Months 7–9):** Generate **RA Bills** directly from verified **MB** quantities and enforce **Deviation Statement** threshold routing; conduct mock **CVC / CAG** audit walkthroughs to verify end-to-end traceability and **OTP** logs.
4. **Phase 4 — Circle and Agency Scale-Up (Month 10+):** Roll out standardized **DSR / SSR** item packs, **IS / NBC** rule sets, reusable role templates, and deployment scripts across divisions, circles, and engineering wings with zero vendor lock-in.
