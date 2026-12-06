# **Software Requirements Specification (SRS)**

# **Bharat Open Asset and Statutory Works System (BOAS-WS)**

**Document version:** 2.0\
**Date:** 6 December 2026\
**Status:** Proposed specification for technology development and stakeholder consultation\
**Development philosophy:** Open-source, open standards, single-model architecture, continuous engineering integration and professional autonomy.

**Target domain:** Indian construction and infrastructure industry, including public works departments, private engineering consultants, contractors, developers, infrastructure authorities, academic institutions and asset owners.

**Core design ethos:**

> One Asset. One Authoritative Model. Multiple Representations. Continuous Engineering Integration. Open Technology. Professional Responsibility.

# **PART I — VISION, PURPOSE AND FOUNDATIONAL PRINCIPLES**

## **1. Background and rationale**

### **1.1 Background**

Building Information Modelling (BIM) promises an integrated digital representation of a constructed asset, enabling collaboration, coordinated engineering, reliable information exchange, construction planning and lifecycle management.

However, prevailing BIM implementations frequently rely upon:

- Independently maintained discipline-specific models.
- Periodic federation and reconciliation of engineering information.
- Application-specific parametric representations.
- Proprietary file formats and software ecosystems.
- Dedicated coordination personnel.
- Repeated information conversion and exchange.
- Significant recurring software expenditure.
- Product-specific training and certification.
- Construction and contractual workflows that remain disconnected from engineering models.

Although these approaches have delivered benefits in numerous projects, they do not necessarily represent the most efficient or technically appropriate realisation of the fundamental objectives of BIM.

BOAS-WS shall investigate and implement an alternative architecture in which the asset itself, rather than the authoring application or engineering discipline, constitutes the primary unit of information.

Existing commercial and open-source BIM practices shall serve as sources of experience and reusable technology, but shall not constitute constraints on fundamental architectural innovation.

### **1.2 Vision**

To develop an open, independently implementable engineering information architecture and associated software ecosystem that maintains a single authoritative representation of a constructed asset throughout its lifecycle.

The system shall integrate engineering intent, physical geometry, analytical representations, construction activities, contractual information, field observations, statutory records, financial approvals and asset maintenance.

It shall enable professionals to work within familiar engineering practices while benefiting from continuous digital coordination, reproducible engineering analysis, automated information management and vendor-independent ownership of asset information.

### **1.3 Mission**

The mission of BOAS-WS shall be to:

1. Develop core engineering information technology rather than merely reproduce established commercial software workflows.
2. Establish an open engineering information specification supporting complete parametric modelling and engineering intent.
3. Replace unnecessary fragmentation of engineering information with a single authoritative asset model.
4. Enable continuous coordination through controlled engineering changes, dependency validation and semantic merging.
5. Integrate design, construction, measurement, contractual management and asset lifecycle information.
6. Support Indian engineering practices, terminology, statutory procedures and contractual requirements natively.
7. Deliver measurable professional and economic benefits sufficient to encourage voluntary adoption.
8. Strengthen India's technological capability and long-term control over infrastructure information.
9. Enable independent software developers and institutions to develop compatible applications.
10. Reuse and improve existing open-source technologies wherever technically appropriate.

### **1.4 Relationship with existing BIM ecosystems**

BOAS-WS shall neither be defined as a replacement for a particular commercial product nor be architecturally constrained by that product's existing practices.

Applications such as Autodesk Revit, Civil 3D, Bentley products, FreeCAD, Bonsai and other engineering applications may participate in the BOAS-WS ecosystem through documented interfaces.

No application shall receive privileged status merely because of its existing market share.

The system shall compete on engineering effectiveness, productivity, information completeness, accessibility, openness and total cost of ownership.

## **2. Foundational principles**

The following principles shall govern all architectural and implementation decisions.

| ID   | Principle                  | Requirement                                                                                                                     |
| ---- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| P-01 | Single-asset truth         | One authoritative engineering model for each asset                                                                              |
| P-02 | Multiple representations   | Discipline-specific, analytical, construction and contractual representations derived from or linked to the authoritative model |
| P-03 | Continuous integration     | Engineering changes validated and coordinated before authoritative integration                                                  |
| P-04 | Professional authority     | Engineering decisions remain the responsibility of competent professionals                                                      |
| P-05 | Coordination by design     | No mandatory dependence on a separate BIM coordinator                                                                           |
| P-06 | Parametric completeness    | Preserve parameters, constraints, feature history, dependencies and engineering intent                                          |
| P-07 | Open specifications        | Independently implementable information standards                                                                               |
| P-08 | Indian practice            | Native support for Indian engineering and construction procedures                                                               |
| P-09 | Configurability            | Terminology, workflows, standards and organisational structures configurable                                                    |
| P-10 | Value-driven adoption      | Adoption justified by measurable professional benefits                                                                          |
| P-11 | Institutional independence | No dependence on government mandates or individual vendors                                                                      |
| P-12 | Integration                | Compatibility with existing engineering, construction and financial systems                                                     |
| P-13 | Assisted automation        | Consequential automated outputs subject to professional verification                                                            |
| P-14 | Quantity integrity         | Distinction between design, contractual, executed, certified and payable quantities                                             |
| P-15 | Reproducibility            | Independent verification of engineering decisions and assessments                                                               |
| P-16 | Data sovereignty           | Long-term ownership, accessibility and portability of asset information                                                         |
| P-17 | Technology reuse           | Extend suitable existing open-source technologies                                                                               |
| P-18 | Progressive development    | Incremental implementation without compromising foundational architecture                                                       |

### **2.1 Technology shall serve the profession**

Engineering terminology, responsibilities, approval procedures and professional practices shall not be unnecessarily altered to accommodate software limitations.

Where established practices are inefficient, the system may support improved procedures, provided such improvements are justified by engineering, contractual or administrative requirements rather than vendor-specific constraints.

### **2.2 Voluntary and value-driven adoption**

The system shall provide sufficient practical benefits that professionals and organisations choose to adopt it without requiring:

- Mandatory government directives.
- Compulsory BIM deliverables.
- Vendor-sponsored promotion.
- Adoption by every participant in the construction supply chain.
- Replacement of all existing engineering applications.

Individual professionals and organisations shall be able to obtain meaningful benefits from partial adoption.

### **2.3 Openness as a foundational requirement**

The openness of BOAS-WS shall extend beyond the publication of software source code.

It shall encompass:

- Information schemas.
- Modelling semantics.
- Parametric representations.
- Engineering dependency definitions.
- Application programming interfaces.
- Validation rules.
- Exchange protocols.
- Version management.
- Conformance testing.
- Data migration procedures.
- Specification governance.

Independent organisations shall be able to develop compatible implementations without requiring permission from, or dependence upon, the original software development organisation, subject to the applicable open licences.

## **3. Target users and application domains**

### **3.1 Public sector**

The system shall support, through appropriate domain configurations:

- Central Public Works Department (CPWD).
- Military Engineer Services (MES).
- Indian Railways.
- National Highways Authority of India (NHAI).
- State Public Works Departments.
- Irrigation and water resources departments.
- Municipal corporations and urban development authorities.
- Public sector undertakings.
- Government educational and healthcare institutions.

### **3.2 Private sector**

The system shall also support:

- Individual architects and engineers.
- Structural engineering consultants.
- Building services consultants.
- Quantity surveyors.
- Project management consultants.
- Small and medium construction contractors.
- Large engineering, procurement and construction companies.
- Real estate developers.
- Industrial and infrastructure asset owners.
- Facility management organisations.

### **3.3 Academic and research institutions**

The system shall provide an open technological foundation for research and education in:

- Building Information Modelling.
- Computational engineering.
- Parametric modelling.
- Geometry and topology.
- Structural analysis and design.
- Finite element methods.
- Construction management.
- Engineering information science.
- Semantic version control.
- Automated engineering validation.
- Digital twins and infrastructure asset management.

Academic participation shall extend beyond product-specific training to the development, validation and improvement of core technology.

# **PART II — SYSTEM ARCHITECTURE**

## **4. Overall architectural framework**

BOAS-WS shall be developed as a modular engineering information ecosystem, rather than a monolithic application.

## **BOAS-WS reference architecture**

Conceptual architecture. Applications and domain modules operate on a common engineering information foundation.

### **4.1 Architectural layers**

| Layer                       | Primary responsibility                                        |
| --------------------------- | ------------------------------------------------------------- |
| Open specification layer    | Defines information structure and semantics                   |
| Authoritative asset layer   | Maintains approved asset information                          |
| Parametric modelling layer  | Maintains engineering intent and model behaviour              |
| Geometry layer              | Evaluates physical geometry and topology                      |
| Dependency layer            | Maintains relationships and change consequences               |
| Transaction layer           | Manages proposals, commits, versions and merges               |
| Validation layer            | Performs automated engineering and information checks         |
| Professional approval layer | Enforces delegated authority and responsibility               |
| Domain layer                | Supports engineering, construction and statutory workflows    |
| Application layer           | Provides desktop, web, mobile and external application access |
| Integration layer           | Connects existing and future information systems              |

### **4.2 Separation of core technology and applications**

The engineering information specification, data management engine and modelling services shall remain independent of any particular graphical user interface.

Multiple applications shall be capable of operating on the same engineering information architecture.

The system may provide reference applications for:

- Parametric engineering authoring.
- Structural and other engineering analysis.
- Model inspection.
- Construction planning.
- Quantity estimation.
- Field measurements.
- Statutory registers.
- Contractor billing.
- Asset management.

Third-party applications shall be able to provide equivalent or specialised functionality.

## **5. Single authoritative asset model (FR-01)**

### **5.1 Fundamental requirement**

**FR-01.1:** The system shall maintain one logically authoritative engineering model for each physical asset.

**FR-01.2:** Engineering disciplines shall constitute classifications, responsibilities and access scopes within that model, rather than independent authoritative model boundaries.

**FR-01.3:** The system shall not require periodic federation of separately maintained discipline models as its primary coordination mechanism.

**FR-01.4:** Working copies, branches, analytical representations and external application models shall be permitted, provided their relationship to the authoritative asset model is explicitly maintained.

**FR-01.5:** Approved engineering changes shall be integrated into the authoritative asset model through controlled transactions.

### **5.2 One model does not imply one file**

The authoritative asset model may be physically distributed across:

- Database tables.
- Spatial and graph structures.
- Document stores.
- Geometry caches.
- Version repositories.
- Local working copies.
- Distributed storage infrastructure.

The logical integrity of the asset model shall be independent of its physical storage arrangement.

There shall be one identifiable authoritative approved state for a defined asset and release context.

### **5.3 Multiple representations**

Different representations serve different professional purposes without becoming competing sources of asset truth.

**FR-01.6:** The system shall support configurable representations for:

- Architecture.
- Civil and structural engineering.
- Building services.
- Structural analytical models.
- Geotechnical representations.
- Hydraulic and environmental analysis.
- Construction activities.
- Drawings and documentation.
- Quantity measurement.
- Contract administration.
- Financial management.
- Operation and maintenance.

**FR-01.7:** Each representation shall preserve persistent references to its associated asset objects.

**FR-01.8:** Information common to multiple representations shall be maintained once wherever semantically appropriate.

**FR-01.9:** Purpose-specific abstractions shall be permitted where engineering requirements differ.

For example, a physical beam may be represented as a three-dimensional reinforced concrete member in the physical representation and as a line element with specified end offsets and releases in the structural analytical representation.

These representations shall coexist without requiring two independently maintained authoritative definitions of the beam.

### **5.4 Asset hierarchy**

The system shall support configurable hierarchies including:

- Portfolio.
- Programme.
- Project.
- Site.
- Asset.
- Structure or block.
- Storey or level.
- Zone.
- Alignment and chainage.
- System.
- Component.
- Element.
- Subcomponent.

Relationships between multiple projects, contracts and assets shall be supported.

### **5.5 Lifecycle states**

The authoritative model shall distinguish:

- Existing conditions.
- Proposed design.
- Approved design.
- Good for Construction (GFC) release.
- Work under execution.
- Verified as-built conditions.
- Operational asset condition.
- Proposed alteration.
- Demolished or decommissioned components.

Historical approved states shall remain accessible.

A verified as-built deviation shall not silently overwrite the historical design against which the work was authorised.

## **6. Open engineering information specification (FR-02)**

### **6.1 Objective**

BOAS-WS shall develop an independently implementable Open Engineering Information Specification, provisionally referred to as **OEIS**.

The specification shall constitute a core technological deliverable, separate from any reference software application.

The provisional name may be revised through project governance.

### **6.2 Relationship with IFC**

**FR-02.1:** The system shall reuse suitable IFC semantics, classifications, relationships and geometric representations wherever appropriate.

**FR-02.2:** The system shall support extensions necessary to preserve complete parametric modelling information, engineering intent, construction information and engineering transaction history.

**FR-02.3:** IFC compatibility shall be maintained without restricting the native architecture to the limitations of a particular IFC version or implementation.

**FR-02.4:** The project shall not defer essential technological development while awaiting future international standard revisions.

### **6.3 Required information layers**

The open specification shall define:

| Information layer | Required content                                  |
| ----------------- | ------------------------------------------------- |
| Identity          | Persistent object and asset identifiers           |
| Semantic          | Object classes, types and engineering meaning     |
| Parameter         | Dimensions, variables, units and expressions      |
| Constraint        | Geometric and engineering restrictions            |
| Feature           | Geometry generation and modification operations   |
| Dependency        | Relationships and regeneration order              |
| Geometry          | Solid, surface, curve and spatial representations |
| Analytical        | Engineering analysis idealisations and inputs     |
| Decision          | Design choices, assumptions and justifications    |
| Construction      | Activities, methods and execution states          |
| Contractual       | BOQ, agreement and measurement relationships      |
| Transaction       | Versions, changes, reviews and approvals          |
| Evidence          | Field observations and supporting documents       |

### **6.4 Open specification governance**

The specification shall include:

- Publicly accessible documentation.
- A suitable open specification licence.
- Machine-readable schema definitions.
- Explicit units and dimensional semantics.
- Version compatibility rules.
- Extension mechanisms.
- Reference implementations.
- Conformance test suites.
- Example datasets.
- Migration procedures.
- Publicly documented change proposals.
- Independent implementation guidance.

An application shall not be considered fully conformant merely because it can display the geometry generated by another implementation.

Conformance profiles shall distinguish viewing, information exchange, parametric editing, analytical exchange and full engineering transactions.

### **6.5 Native model portability**

**FR-02.5:** The complete authoritative asset model shall be exportable in a documented open representation.

**FR-02.6:** Export and subsequent import into a compatible implementation shall preserve the information required to reconstruct model behaviour.

**FR-02.7:** Exportability shall not depend on a commercial subscription, proprietary online service or the continued availability of a particular vendor.

**FR-02.8:** Every exchange operation shall report unsupported, omitted, approximated or transformed information.

Silent information loss shall not be permitted.

## **7. Open parametric modelling architecture (FR-03)**

### **7.1 Fundamental requirement**

The authoritative model shall preserve the information required to generate, regenerate and modify engineering geometry.

The system shall distinguish between:

- Engineering intent.
- Parametric definitions.
- Geometric constraints.
- Feature operations.
- Evaluated geometry.
- Derived documentation.

Evaluated geometry alone shall not constitute the complete engineering model.

### **7.2 Example of engineering intent**

Consider an RCC column defined using the intersection of two structural grids and the elevations of two successive floor levels.

Its position shall be expressible as:

\\[ P_c=\operatorname{Intersection}(G_A,G_2) \\]

Its height shall be expressible as:

\\[ H_c=Z\_{\text{upper level}}-Z\_{\text{lower level}} \\]

The model shall preserve these relationships rather than merely store the resulting coordinates and height.

Changes to grids or levels shall trigger regeneration or professional review of affected objects.

### **Illustrative parametric behaviour**

Storey height

**3.00 m**

Column width

**400 mm**

Derived column height

## **3.00 m**

Gross concrete volume

## **0.720 m³**

Concept demonstration with a fixed depth of 600 mm. Changing an engineering parameter regenerates the geometry and dependent quantity. This is not a structural design verification.

### **7.3 Parametric entities**

**FR-03.1:** The system shall support:

- Named parameters.
- Typed values.
- Physical units.
- Variables.
- Mathematical expressions.
- Enumerated properties.
- Conditional expressions.
- References to other engineering objects.
- User-defined parameters.
- Parameter inheritance and overrides.

### **7.4 Constraint representation**

**FR-03.2:** The system shall represent geometric constraints including:

- Coincidence.
- Parallelism.
- Perpendicularity.
- Distance.
- Angle.
- Alignment.
- Tangency.
- Symmetry.
- Dimensional equality.
- Relative position.

It shall also support engineering constraints, including minimum clearances, cover requirements, permitted slopes, dimensional tolerances and other explicitly defined requirements.

### **7.5 Feature representation**

**FR-03.3:** The system shall support an extensible vocabulary of modelling operations, including:

- Sketch and profile creation.
- Extrusion.
- Revolution.
- Sweep.
- Loft.
- Boolean union.
- Boolean subtraction.
- Intersection.
- Fillet and chamfer.
- Pattern generation.
- Openings.
- Hosted elements.
- Reinforcement generation.

The semantics of each supported operation shall be documented.

### **7.6 Dependency graph**

**FR-03.4:** The system shall maintain an explicit dependency graph connecting parameters, constraints, features, objects, analytical representations, quantities and documentation.

The dependency engine shall identify:

- Direct dependencies.
- Indirect dependencies.
- Invalid references.
- Circular dependencies.
- Regeneration requirements.
- Affected engineering decisions.
- Affected construction and contractual records.

Coupled constraint systems shall be supported where appropriate; invalid cyclic dependencies shall not be silently accepted.

### **7.7 Geometry regeneration**

**FR-03.5:** The system shall regenerate affected geometry following valid parameter or constraint changes.

**FR-03.6:** Regeneration failures shall be reported without corrupting the previously approved model state.

**FR-03.7:** Regenerated models shall preserve stable engineering identities wherever possible.

**FR-03.8:** The system shall explicitly address the topological naming problem, including persistent references to faces, edges and feature-generated geometry.

### **7.8 Portable expressions and rules**

Expressions shall use a documented, platform-independent representation.

Their execution shall be restricted to authorised operations. Arbitrary executable code embedded in imported models shall not be trusted or executed without appropriate security controls.

Numerical precision, tolerances, evaluation order and supported solver behaviour shall be documented.

### **7.9 Parametric IFC exchange**

The system shall initially investigate and implement an IFC-compatible exchange package containing additional open parametric information.

An illustrative package structure is:

```
asset-package/
├── manifest.json
├── asset.ifc
├── parameters.json
├── constraints.json
├── features.json
├── dependencies.json
├── engineering-decisions.json
├── analytical-representations/
├── construction-information/
├── supporting-documents/
└── signatures/
```

The exact serialization formats shall be determined through implementation and interoperability testing.

Such a package shall constitute one logical asset model, notwithstanding its representation through multiple physical files.

Conventional IFC-compatible applications may consume the information they support. OEIS-compatible applications shall be capable of reconstructing the additional parametric and engineering behaviour within their declared conformance profiles.

### **7.10 Independent implementation test**

The project shall ultimately demonstrate that a parametric model created in one compatible application can be:

1. Exported through the open specification.
2. Imported into an independently implemented compatible application.
3. Modified parametrically.
4. Regenerated correctly.
5. Exported again.
6. Reintegrated without loss of supported engineering information.

This shall constitute a major technical acceptance criterion.

# **PART III — COLLABORATIVE ENGINEERING AND CONTINUOUS INTEGRATION**

## **8. Semantic version control and engineering transactions (FR-04)**

### **8.1 Objective**

The system shall implement Git-inspired engineering collaboration in which professionals propose, review, validate and integrate changes into the authoritative asset model.

The implementation shall operate at the level of engineering meaning and relationships rather than merely comparing textual or binary files.

### **8.2 Engineering transaction terminology**

| Concept        | Definition                                                     |
| -------------- | -------------------------------------------------------------- |
| Repository     | Persistent collection of asset information and its history     |
| Baseline       | Identifiable accepted model state                              |
| Working copy   | Local or remote representation used for professional work      |
| Branch         | Isolated development of proposed changes                       |
| Changeset      | Collection of related engineering modifications                |
| Commit         | Persistently recorded changeset                                |
| Difference     | Semantic, geometric or parametric comparison                   |
| Merge proposal | Request to integrate committed changes                         |
| Conflict       | Incompatibility requiring automated or professional resolution |
| Merge          | Controlled integration into a target model state               |
| Release        | Authorised model state issued for a defined purpose            |
| Revert         | Traceable corrective transaction reversing specified changes   |

These terms shall be configurable in user-facing interfaces.

### **8.3 Authoritative baseline and distributed working copies**

**FR-04.1:** The system shall maintain a logically authoritative approved baseline while permitting distributed professional working copies.

**FR-04.2:** Centralised, distributed and hybrid deployment configurations shall be supported progressively.

**FR-04.3:** Professionals shall be able to undertake engineering work independently without unrestricted simultaneous modification of the approved baseline.

**FR-04.4:** Each working copy shall identify the baseline or commit from which it was derived.

**FR-04.5:** Offline engineering work shall be supported, subject to validation and synchronisation before authoritative integration.

### **8.4 Commit requirements**

Each commit shall record, as applicable:

- Unique commit identifier.
- Parent baseline or commit identifiers.
- Responsible professional.
- Organisation and role.
- Date and time.
- Objects affected.
- Previous and proposed values.
- Parameter and constraint modifications.
- Geometry modifications.
- Design decisions and reasons.
- Supporting calculations or documents.
- Applicable validation results.
- Approval status.

Commits shall not automatically acquire GFC or other authoritative approval status merely because they have been recorded.

### **8.5 Semantic difference engine**

**FR-04.6:** The system shall provide meaningful comparisons between engineering states.

Examples include:

| Modification                  | Semantic difference                                   |
| ----------------------------- | ----------------------------------------------------- |
| Column width changed          | Section dimension increased                           |
| Floor elevation modified      | Storey level changed                                  |
| Concrete grade modified       | Material specification changed                        |
| Door relocated                | Opening position changed                              |
| Beam support altered          | Structural connectivity or boundary condition changed |
| Reinforcement revised         | Bar arrangement and associated quantities changed     |
| DSR item amended              | Contractual classification or rate reference changed  |
| Construction activity delayed | Schedule relationship or completion date changed      |

The difference engine shall distinguish changes to engineering intent from changes resulting solely from regeneration or numerical representation.

### **8.6 Semantic merge engine**

**FR-04.7:** The system shall perform common-ancestor-based comparison of proposed changes against the current target baseline.

**FR-04.8:** Compatible independent modifications may be merged automatically where authorised by policy.

**FR-04.9:** The system shall detect conflicts arising from:

- Concurrent modifications to the same parameter.
- Incompatible constraints.
- Conflicting object creation or deletion.
- Invalidated dependencies.
- Geometrical interference.
- Analytical inconsistencies.
- Changes to previously approved design decisions.
- Contractual or statutory inconsistencies.
- Modification of information outside delegated authority.

### **8.7 Merge validation**

Every authoritative merge shall undergo applicable validation.

Validation shall cover:

1. Schema and information integrity.
2. Authorisation.
3. Parameter and constraint consistency.
4. Dependency integrity.
5. Geometry regeneration.
6. Geometrical coordination.
7. Applicable engineering checks.
8. Required professional reviews.
9. Contractual and construction impacts where applicable.

Validation results shall explicitly distinguish:

- Passed.
- Failed.
- Not applicable.
- Not evaluated.
- Professional review required.

A merge shall not be represented as having established complete engineering safety merely because all implemented automated tests have passed.

### **8.8 Atomic integration**

Authoritative integration shall be transactional.

The system shall prevent partial integration that leaves the authoritative asset in an inconsistent state.

Where a changeset cannot be integrated successfully, the previous accepted baseline shall remain intact.

### **8.9 Engineering history**

The system shall preserve complete engineering history, including approved, rejected, superseded and reverted proposals.

Approved historical records shall not be destructively modified.

Corrections shall be introduced through traceable subsequent transactions.

## **9. Continuous multidisciplinary coordination (FR-05)**

### **9.1 Coordination as a native architectural capability**

Multidisciplinary coordination shall be a foundational capability of BOAS-WS, available from the first demonstrable implementation.

It shall not be treated solely as a subsequent activity performed after independent discipline models have been completed.

### **9.2 Continuous engineering integration workflow**

## **Engineering change lifecycle**

Professional changes become authoritative only after the applicable validation and approval requirements are satisfied.

### **9.3 Impact analysis**

**FR-05.1:** The system shall identify the possible consequences of proposed engineering modifications.

Impact analysis shall consider:

- Physical geometry.
- Structural load paths.
- Analytical representations.
- Services routing.
- Clearances and accessibility.
- Fire and life safety requirements.
- Architectural functionality.
- Material quantities.
- Construction activities.
- Drawings and schedules.
- Approved measurements.
- Contractual quantities.
- Cost and time implications.

### **9.4 Illustrative multidisciplinary scenario**

A structural engineer proposes increasing the depth of a beam from 450 mm to 600 mm.

The system shall identify, where relevant:

| Affected information                 | Required action                             |
| ------------------------------------ | ------------------------------------------- |
| Structural analytical representation | Update or invalidate previous analysis      |
| Beam reinforcement                   | Regenerate or request design review         |
| Ceiling clearance                    | Check against architectural requirements    |
| Services routing                     | Check intersections and required clearances |
| Concrete quantity                    | Recalculate model-derived quantity          |
| Formwork quantity                    | Recalculate                                 |
| Structural drawings                  | Regenerate or mark for review               |
| Construction programme               | Identify affected activities                |
| Agreement quantity                   | Identify potential contractual deviation    |
| Already executed work                | Raise a construction-stage exception        |

The affected professionals shall receive the information necessary to review the proposal.

### **9.5 Responsibility-based coordination**

**FR-05.2:** Coordination issues shall be routed to the professionals responsible for the affected engineering information.

The system shall support resolution by:

- The originating professional.
- The affected professional.
- Joint professional agreement.
- The project lead.
- A designated competent authority.
- An authorised proof consultant or technical specialist.

Escalation shall not permit an individual to override engineering or statutory responsibilities outside their competence and authority.

### **9.6 Elimination of software-induced coordination roles**

**FR-05.3:** The system shall not require a separate BIM coordinator merely to combine discipline-specific models, transfer information or detect routine model inconsistencies.

An organisation may appoint an information manager, design coordinator or other coordination professional where project complexity warrants such a role.

The creation of such a role shall remain an organisational decision rather than a mandatory consequence of software architecture.

### **9.7 Engineering notifications and thresholds**

**FR-05.4:** Notifications shall be based on affected responsibilities, engineering significance and configurable thresholds.

The system shall support:

- Informational notifications.
- Review requests.
- Objection or acceptance requests.
- Mandatory approval requests.
- Blocking validation failures.
- Escalation notices.

Routine low-impact modifications may be integrated according to authorised policies without unnecessary notifications.

Safety-critical, statutory or materially consequential changes shall not be suppressed merely because they fall below a numerical threshold.

### **9.8 Resolution timelines**

The system shall support configurable service-level agreements (SLAs), response periods and escalation paths.

Expired response periods shall not automatically constitute technical approval unless explicitly permitted for the relevant non-safety-critical workflow.

# **PART IV — ENGINEERING AUTHORING, ANALYSIS AND DOCUMENTATION**

## **10. Engineering authoring applications (FR-06)**

### **10.1 Reference authoring environment**

BOAS-WS shall provide or facilitate at least one open-source reference parametric authoring application.

The authoring environment shall demonstrate the capabilities of the open engineering information specification.

It shall not become the exclusive means of creating or modifying BOAS-WS-compatible models.

### **10.2 Initial authoring capabilities**

The reference implementation shall progressively support:

- Structural grids.
- Levels and storeys.
- Foundations.
- Columns.
- Beams.
- Slabs.
- Structural walls.
- Masonry walls.
- Openings.
- Doors and windows.
- Stairs.
- Reinforcement.
- Building services elements.
- Materials and specifications.
- Construction finishes.

The initial demonstrator may implement a restricted but complete subset appropriate to a simple RCC framed building.

### **10.3 Interchangeable authoring interfaces**

**FR-06.1:** The architecture shall support desktop, browser-based and specialised engineering authoring applications.

**FR-06.2:** Existing open-source applications may be extended to act as reference clients.

**FR-06.3:** Engineering semantics and parametric behaviour shall not be defined exclusively by the implementation details of a particular graphical application.

### **10.4 External authoring applications**

Professionals shall be permitted to use engineering applications of their choice.

Where an external application cannot preserve the complete native information representation, its output shall be treated as a proposed partial update.

The integration mechanism shall:

- Identify the originating model baseline.
- Map persistent engineering identities.
- Detect modifications.
- Preserve unaffected native information.
- Report unsupported information.
- Submit resulting changes for semantic validation and approval.

A partial external model shall not silently replace the authoritative asset model.

### **10.5 Progressive authoring without coding**

Routine modelling, engineering review, quantity extraction and construction workflows shall be accessible through graphical interfaces without requiring users to write computer programs.

Scripting and application development interfaces may additionally be provided for advanced users and automation.

## **11. Engineering analysis and reproducible design (FR-07)**

### **11.1 Objective**

The system shall preserve sufficient engineering information to enable independent reproduction and verification of engineering assessments.

Engineering decisions shall be treated as first-class model information rather than undocumented assumptions residing exclusively within individual analysis applications.

### **11.2 Physical and analytical representations**

The system shall distinguish the physical representation of an asset from its analytical representations.

The analytical representation may contain entities not directly corresponding to physical objects, including:

- Analytical nodes.
- Finite elements.
- Rigid links.
- Springs.
- Constraints.
- Reference axes.
- Load application points.
- Idealised boundary conditions.

Their relationship to the physical asset and the engineering decisions justifying their use shall be preserved.

### **11.3 Structural engineering information**

**FR-07.1:** The system shall progressively support representation of:

| Category             | Required information                                             |
| -------------------- | ---------------------------------------------------------------- |
| Geometry             | Member dimensions, locations, connectivity and offsets           |
| Materials            | Strength, stiffness, density and constitutive properties         |
| Analytical elements  | Beam, truss, shell, solid, spring and other element types        |
| Boundary conditions  | Supports, restraints, releases and prescribed displacements      |
| Loading              | Dead, imposed, wind, seismic, thermal and other applicable loads |
| Combinations         | Load factors and combination definitions                         |
| Analysis methods     | Linear, nonlinear, static, dynamic and other supported methods   |
| Modelling decisions  | Effective stiffness, cracking, diaphragms and idealisations      |
| Numerical settings   | Mesh, convergence criteria and tolerances                        |
| Design provisions    | Applicable standards, editions and design parameters             |
| Analysis results     | Forces, reactions, stresses, displacements and other results     |
| Design verification  | Capacity, demand, utilisation and governing checks               |
| Professional remarks | Exceptions, limitations and special considerations               |

### **11.4 Design decisions as information objects**

**FR-07.2:** Consequential engineering decisions shall be representable as explicit information objects.

A design decision shall include, where applicable:

- Decision identifier.
- Responsible engineer.
- Associated asset elements.
- Design context.
- Selected parameter or modelling approach.
- Technical justification.
- Applicable standard and edition.
- Supporting evidence or calculations.
- Conditions under which the decision remains valid.
- Approval status.
- Model revision.

### **11.5 Independent engineering analysis**

**FR-07.3:** The system shall support interchange with multiple compatible engineering analysis applications.

**FR-07.4:** The project shall progressively integrate suitable open-source analysis solvers.

**FR-07.5:** Use of a specific solver shall not be mandatory.

**FR-07.6:** Analysis results shall identify the input model revision, solver, solver version, settings, execution date and relevant numerical tolerances.

### **11.6 Reproducibility requirements**

Given the same accepted engineering decisions and compatible analytical inputs, independent analysis implementations shall produce results consistent within defined, technically justified tolerances.

Where alternative software or analytical formulations produce materially different results or safety conclusions, the differences shall be identified and referred to the responsible professionals.

The system shall not require numerical identity between different valid finite element formulations.

### **11.7 Invalidation of previous analyses**

A change affecting an accepted engineering analysis shall cause the relevant results to be:

- Revalidated automatically where justified.
- Marked as requiring regeneration.
- Marked as requiring professional review.
- Invalidated where the underlying assumptions no longer apply.

Previously accepted analysis results shall remain available historically but shall not be presented as current verification when their input state has become invalid.

### **11.8 Additional engineering domains**

The architecture shall permit extension to:

- Geotechnical engineering.
- Hydraulic engineering.
- Transportation engineering.
- Thermal and energy analysis.
- Building services engineering.
- Fire engineering.
- Environmental assessment.
- Infrastructure deterioration and maintenance analysis.

## **12. Engineering standards and automated verification (FR-08)**

### **12.1 Applicable standards**

The system shall support configurable engineering standards, including relevant editions of:

- Indian Standards published by the Bureau of Indian Standards.
- National Building Code of India.
- Indian Roads Congress standards.
- Departmental specifications.
- Railway engineering standards.
- Project-specific technical specifications.
- International standards where contractually applicable.

### **12.2 Rule classification**

Automated checks shall be classified according to their technical scope.

| Classification                | Example                                           |
| ----------------------------- | ------------------------------------------------- |
| Information completeness      | Concrete grade not specified                      |
| Dimensional verification      | Required opening width                            |
| Geometric coordination        | Service duct intersecting a beam                  |
| Prescriptive engineering rule | Specified reinforcement spacing                   |
| Analytical verification       | Member demand against calculated capacity         |
| Construction verification     | Measured dimension against tolerance              |
| Contractual verification      | Quantity exceeding authorised agreement provision |
| Administrative verification   | Approval outside delegated authority              |

### **12.3 Rule definitions**

**FR-08.1:** Each automated rule shall identify:

- Unique rule identifier.
- Applicable standard.
- Edition and clause.
- Scope of applicability.
- Required inputs.
- Validation method.
- Units and tolerances.
- Exceptions.
- Severity.
- Version.
- Verification status.
- Known limitations.

### **12.4 Rule execution**

Rules shall be executable independently of the application used to create the asset model.

The system shall support rule execution during:

- Engineering authoring.
- Change proposals.
- Semantic merging.
- Design verification.
- GFC release.
- Field measurement.
- Quality inspections.
- Contractual certification.

### **12.5 Professional verification**

Automated checks shall assist and not replace the judgement of competent professionals.

The system shall not claim complete compliance with IS 456, IS 800, NBC or any other standard unless the complete applicable assessment has actually been performed and appropriately verified.

A result indicating that all implemented rules have passed shall not be represented as comprehensive structural safety certification.

### **12.6 Standards content and intellectual property**

Machine-readable rule libraries shall be developed subject to applicable copyright, licensing and permissions.

The project shall investigate appropriate arrangements with standards organisations for the development and distribution of reusable engineering validation libraries.

## **13. Drawings, schedules and engineering documentation (FR-09)**

### **13.1 Single-source documentation**

The system shall generate engineering documentation from the authoritative asset model wherever practicable.

Derived documentation shall not become an independently maintained source of engineering truth.

### **13.2 Supported documentation**

The system shall progressively support:

- Plans.
- Elevations.
- Sections.
- Structural framing drawings.
- Reinforcement detailing.
- Foundation layouts.
- Building services drawings.
- Construction details.
- Quantity schedules.
- Door and window schedules.
- Material schedules.
- Bar bending schedules.
- Construction activity schedules.

### **13.3 Representation-specific annotations**

Drawings shall support purpose-specific annotations, dimensions, detailing information and presentation requirements.

These shall be stored as associated information with explicit relationships to their underlying engineering objects.

Manual annotations shall not silently override authoritative engineering properties.

### **13.4 Change propagation**

Model changes shall automatically regenerate compatible documentation or identify documentation requiring review.

### **13.5 GFC releases**

A GFC release shall identify:

- Applicable authoritative model state.
- Included drawings and documents.
- Approved engineering decisions.
- Verification results.
- Responsible approving professionals.
- Release date.
- Applicable construction scope.
- Superseded releases where relevant.

The system shall support formal releases for purposes other than construction, including tendering, procurement, statutory submission and as-built handover.

# **PART V — CONSTRUCTION AND CONTRACTUAL INFORMATION**

## **14. Construction activity model (FR-10)**

### **14.1 Fundamental distinction**

An engineering element represents a physical or functional component of an asset.

A construction activity represents an operation performed to construct, install, inspect, modify, maintain or remove that component.

The system shall not assume a one-to-one relationship between asset elements and construction activities.

### **14.2 Example: RCC column**

One physical column is associated with multiple independently planned, measured and inspected construction activities.

### **14.3 Activity information**

**FR-10.1:** Each activity shall support:

- Persistent activity identifier.
- Description.
- Associated asset elements.
- Work breakdown structure.
- Construction methodology.
- Predecessors and successors.
- Planned duration.
- Baseline dates.
- Forecast dates.
- Actual dates.
- Labour, material and equipment requirements.
- Applicable inspection requirements.
- Quantity and measurement relationships.
- Responsible organisation.
- Progress status.
- Contractual references.

### **14.4 Finishes as construction activities**

Finishes such as plastering, painting, distempering, protective coatings and waterproofing shall be representable as construction activities associated with applicable surfaces or elements.

Where physical layers are required for thermal, geometric, performance or maintenance purposes, they may additionally be represented in the physical asset model.

The system shall not require unnecessary geometric duplication merely to calculate quantities or schedule construction activities.

### **14.5 Many-to-many relationships**

The architecture shall support:

- One element associated with multiple activities.
- One activity associated with multiple elements.
- One activity associated with multiple contractual items.
- One contractual item covering multiple activities and elements.
- Multiple contracts contributing to one physical asset.

## **15. Construction planning and progress management (FR-11)**

### **15.1 Planning capabilities**

The system shall progressively support:

- Work breakdown structures.
- Milestones.
- Activity networks.
- Critical path calculations.
- Calendars.
- Resource allocation.
- Baseline and revised schedules.
- Look-ahead planning.
- Actual progress recording.
- Delay identification.
- Forecast completion.
- Schedule impact assessment.

Integration with existing open or commercial scheduling software shall be permitted.

### **15.2 Model-linked scheduling**

Activities shall maintain explicit associations with their relevant asset elements or construction zones.

The system shall support time-dependent visualisation of construction progress without requiring independent schedule-specific duplication of the physical asset model.

### **15.3 Progress classification**

The system shall distinguish:

- Planned progress.
- Reported progress.
- Verified physical progress.
- Certified contractual progress.
- Financial progress.
- Payment progress.

These values shall not automatically be assumed equivalent.

### **15.4 Engineering change impact**

Approved or proposed engineering changes shall identify potentially affected construction activities.

The system shall assist in assessing:

- Work already completed.
- Work currently in progress.
- Rework implications.
- Procurement commitments.
- Resource requirements.
- Programme delays.
- Potential contractual claims.

Professional review shall remain necessary for consequential schedule and contractual decisions.

### **15.5 Hindrances and extension of time**

The system shall support a configurable Hindrance Register and extension-of-time workflow.

Information shall include the cause, affected activities, start and end dates, supporting evidence, responsibility assessment, notices, contractual implications and approval status.

## **16. Quantity information architecture (FR-12)**

### **16.1 Five categories of construction quantities**

The system shall maintain a clear distinction between the following.

| Quantity category    | Definition                                                            |
| -------------------- | --------------------------------------------------------------------- |
| Design quantity      | Quantity derived from the engineering design                          |
| Contractual quantity | Quantity specified in the estimate or agreement                       |
| Executed quantity    | Quantity physically executed at the construction site                 |
| Certified quantity   | Quantity measured and accepted by authorised professionals            |
| Payable quantity     | Quantity eligible for payment under applicable contractual provisions |

### **Illustrative quantity reconciliation**

Design quantity

**7.50 m³**

Agreement quantity

**7.50 m³**

Executed quantity

**7.80 m³**

Certified quantity

**7.50 m³**

Previously paid quantity

**5.00 m³**

Payable in current RA bill

**2.50 m³**

Illustrative RCC quantity example. Excess executed material does not automatically establish entitlement to payment.

### **16.2 Quantity derivation**

**FR-12.1:** Quantities shall be derivable from:

- Parametric geometry.
- Evaluated geometry.
- Engineering attributes.
- Construction activities.
- Manually entered measurements.
- Survey observations.
- Imported measurement records.
- Approved calculation sheets.

### **16.3 Quantity provenance**

Each quantity shall identify:

- Quantity category.
- Source.
- Applicable model revision.
- Calculation method.
- Units.
- Measurement rules.
- Supporting evidence.
- Responsible person.
- Verification status.

### **16.4 Measurement rules**

The system shall distinguish physical quantities from contractual measurement quantities.

For example, geometrical wall area, net area after openings, and area payable under the applicable measurement rules may differ.

Calculation methods and deductions shall remain visible and auditable.

### **16.5 Manual quantity adjustments**

Manual adjustments shall be permitted where justified.

Each adjustment shall record its reason, responsible professional, previous value, revised value and applicable approval.

Silent overriding of generated quantities shall not be permitted.

## **17. Schedule of Rates and BOQ management (FR-13)**

### **17.1 Supported schedules**

The system shall support:

- Delhi Schedule of Rates (DSR).
- State Schedule of Rates (SSR).
- Departmental schedules.
- Project-specific schedules.
- Market-rate items.
- Extra items.
- Substituted items.
- Non-schedule items.

### **17.2 Open rate and measurement libraries**

BOAS-WS shall support the development of reusable, machine-readable Indian rate and measurement libraries.

These libraries shall be independently usable by compatible engineering, estimation and contractual applications.

### **17.3 Item information**

Each schedule item shall support:

- Item code.
- Description.
- Specification references.
- Unit of measurement.
- Applicable schedule and edition.
- Rate.
- Rate applicability.
- Material, labour and equipment components.
- Measurement rules.
- Deduction rules.
- Associated engineering classifications.
- Effective dates.

### **17.4 Contractual rates**

The system shall distinguish published schedule rates from approved contractual rates.

It shall support, as applicable:

- Tender premiums and rebates.
- Item-rate contracts.
- Percentage-rate contracts.
- Lump-sum contracts.
- EPC contracts.
- Milestone-based payments.
- Price variation.
- Rate analysis.
- Additional and substituted items.

Measurement-based payment shall not be assumed applicable to every contract type.

### **17.5 BOQ mapping**

**FR-13.1:** The system shall support many-to-many relationships between engineering elements, construction activities and BOQ items.

**FR-13.2:** Proposed BOQ mappings shall be reviewable by authorised professionals.

**FR-13.3:** Changes to model-derived quantities shall not automatically alter the agreement BOQ or sanctioned contractual entitlement.

### **17.6 Cost estimation**

The system shall progressively support:

- Preliminary estimates.
- Detailed estimates.
- Rate analysis.
- Revised estimates.
- Comparative statements.
- Budget tracking.
- Committed costs.
- Forecast final costs.

# **PART VI — INDIAN PUBLIC WORKS DOMAIN MODULES**

## **18. Configurable statutory and departmental framework (FR-14)**

### **18.1 Domain-specific implementation**

Indian public works requirements shall be implemented as first-class domain modules built upon the common engineering information core.

The system shall support configuration according to applicable departmental manuals, contractual provisions, statutory requirements and delegated financial powers.

The engineering information core shall remain usable independently of these modules.

### **18.2 Terminology configuration**

The software shall support local terminology at the user interface and configurable local or international open standards at the interoperability layer.

| Underlying concept        | Example terminology                          |
| ------------------------- | -------------------------------------------- |
| Measurement record        | MB, e-MB, Digital MB                         |
| Paper measurement record  | p-MB, Paper MB                               |
| Building services         | Services, MEP, MEPF                          |
| Engineering clarification | Technical Query, RFI, Site Clarification     |
| Construction release      | GFC, AFC or approved construction drawing    |
| Work instruction          | Site Order, Site Instruction                 |
| Progress payment          | RA Bill, Running Bill, Interim Payment       |
| Responsible authority     | JE, AE, EE, Engineer-in-Charge, Project Lead |

The semantic identity of the information shall remain independent of its displayed terminology.

The software shall not require professionals to abandon approved departmental terminology merely to use digital technology.

### **18.3 Configurable workflows**

Departments and organisations shall be able to configure:

- Register formats.
- Mandatory information.
- Approval authorities.
- Delegated powers.
- Measurement checking requirements.
- Test-check requirements.
- Financial thresholds.
- Escalation paths.
- Authentication requirements.
- Record retention.
- Language and terminology.
- Contract-specific procedures.

Configurations shall be versioned and validated.

## **19. Measurement Book (FR-15)**

### **19.1 General requirements**

The system shall provide a digital Measurement Book consistent with applicable departmental and contractual requirements.

It shall support conventional measurements, model-assisted measurements and instrument-assisted measurements.

### **19.2 Measurement information**

Measurement records shall support configurable fields including:

- Measurement identifier.
- Measurement Book and page or entry reference.
- Agreement reference.
- Contractor.
- BOQ item.
- DSR/SSR reference.
- Description.
- Location or chainage.
- Number.
- Length.
- Breadth.
- Height or depth.
- Quantity.
- Unit.
- Calculation method.
- Remarks.
- Measurement date.
- Responsible engineer.
- Supporting evidence.
- Associated model elements.
- Construction activity.
- Applicable GFC revision.

Rates and amounts shall be available through associated contractual information or included in registers where the applicable departmental format requires them.

### **19.3 Model-assisted measurement**

**FR-15.1:** The system shall assist engineers in obtaining dimensions and quantities from the engineering model.

**FR-15.2:** Model-derived quantities shall initially constitute proposed or draft measurement information.

**FR-15.3:** Physical execution, contractual admissibility and supporting evidence shall be verified by the authorised professional.

### **19.4 Model-linked visualisation**

Selecting a measurement entry shall enable authorised users to identify the associated element, location, chainage, activity or measured portion of work.

Selecting an element shall enable users to access relevant measurement records.

Model association shall not be mandatory for legitimate measurements that cannot reasonably be represented geometrically.

### **19.5 Partial and cumulative measurements**

The system shall support:

- Partial completion.
- Multiple measurement dates.
- Repeated measurement.
- Cumulative quantities.
- Concealed work.
- Dismantled work.
- Corrected measurements.
- Additional quantities.
- Previously certified quantities.

### **19.6 Paper Measurement Book integration**

Legacy and authorised paper measurement records shall be referenced using configurable p-MB or equivalent identifiers.

The system shall support scanned supporting records, structured transcription and reconciliation without representing a scanned signature as electronic authentication.

### **19.7 Measurement verification**

Measurement checking, test-checking and certification shall follow the configured departmental procedure.

Applicable verification percentages and authority levels shall not be hard-coded as universal requirements.

### **19.8 Measurement correction**

Approved measurements shall be corrected through traceable correction entries, rather than destructive modification of the original certified record.

## **20. Running Account and Final Bills (FR-16)**

### **20.1 Bill generation**

The system shall generate draft RA bills and Final Bills from approved contractual and measurement information.

For measurement-based contracts, quantities shall be derived from applicable certified measurements.

For milestone-based and other contracts, the appropriate contractual payment criteria shall be applied.

### **20.2 Billing components**

The system shall support, as applicable:

- Agreement quantities.
- Previous cumulative billing.
- Current certified quantities.
- Current payable quantities.
- Contractual rates.
- Approved deviations.
- Extra and substituted items.
- Secured advances.
- Mobilisation advances.
- Advance recoveries.
- Retention.
- Security deposits.
- Price variation.
- GST-related provisions.
- Income Tax TDS.
- Labour cess.
- Other contractual recoveries and deductions.
- Net payable amount.

Statutory rates and financial rules shall be maintained as dated, configurable information rather than embedded permanently within software code.

### **20.3 Duplicate billing prevention**

The system shall track the allocation of certified quantities and contractual entitlements to individual bills.

It shall prevent unauthorised duplicate payment while supporting legitimate reversals, supplementary bills, corrections and adjustments.

### **20.4 Draft and authorised bills**

Automatically generated bills shall remain draft records until reviewed and approved by the competent authority.

The system shall distinguish:

- Draft bill.
- Submitted bill.
- Checked bill.
- Certified bill.
- Passed bill.
- Payment instruction.
- Paid amount.
- Reconciled payment.

### **20.5 Financial systems**

The system shall support export or integration of authorised information into existing financial and accounting applications.

It shall not independently initiate government financial transactions without applicable authorisation and verified integration mechanisms.

## **21. Deviation statements and contractual changes (FR-17)**

### **21.1 Deviation tracking**

The system shall identify and record differences between:

- Sanctioned estimates.
- Agreement quantities.
- Approved design quantities.
- Projected final quantities.
- Executed quantities.
- Certified quantities.
- Contractual payments.

### **21.2 Change classification**

The system shall support:

- Quantity deviations.
- Extra items.
- Substituted items.
- Changes in specifications.
- Changes in scope.
- Revised rates.
- Contract amendments.
- Time-related changes.

### **21.3 Sanction workflow**

Deviation and extra-item proposals shall record:

- Technical justification.
- Contractual justification.
- Quantity and rate analysis.
- Financial impact.
- Time impact.
- Associated engineering changes.
- Competent authority.
- Applicable sanction provisions.
- Approval status.

### **21.4 Financial thresholds**

Applicable thresholds and delegated powers shall be configurable according to the department, contract, jurisdiction and effective date.

The system shall flag or block payment according to applicable rules, while supporting authorised exceptions where legally and contractually permitted.

## **22. Bar Bending Schedule (FR-18)**

### **22.1 BBS generation**

The system shall progressively generate Bar Bending Schedules from reinforcement information.

BBS entries shall support:

- Member identification.
- Bar mark.
- Bar diameter.
- Material grade.
- Shape and bend parameters.
- Cutting length.
- Number of bars.
- Total length.
- Nominal unit weight.
- Total weight.
- Location.
- Applicable drawing revision.

### **22.2 Reinforcement information**

The system shall distinguish:

- Design reinforcement.
- Detailed reinforcement.
- Fabrication reinforcement.
- Installed reinforcement.
- Certified reinforcement quantity.

### **22.3 Adjustments**

The system shall support justified adjustments for:

- Laps.
- Anchorage.
- Couplers.
- Hooks and bends.
- Chairs.
- Spacers.
- Fabrication requirements.
- Site modifications.

Wastage and procurement allowances shall be tracked separately from reinforcement forming part of the measured work, unless the applicable contract provides otherwise.

### **22.4 Traceability**

Each BBS entry shall be traceable to its corresponding reinforcement information and applicable drawing or model release.

## **23. Site Order Book and Technical Queries (FR-19)**

### **23.1 Site Order Book**

The system shall maintain a configurable Site Order Book supporting:

- Sequential identifiers.
- Date and time.
- Issuing authority.
- Contractor or recipient.
- Instruction.
- Location or associated asset elements.
- Applicable drawing revision.
- Supporting information.
- Acknowledgement.
- Compliance status.
- Closure.

Acknowledgement of an instruction shall be distinguishable from agreement with its contractual or financial implications.

### **23.2 Technical Queries**

Contractors, engineers and other authorised participants shall be able to raise Technical Queries concerning:

- Design ambiguities.
- Missing information.
- Drawing discrepancies.
- Constructability.
- Site conditions.
- Engineering conflicts.
- Material substitutions.
- Deviations.

Technical Queries shall be routed to the responsible professionals with configurable deadlines and escalation.

### **23.3 Relationship to engineering transactions**

A Technical Query resulting in an engineering modification shall be associated with the relevant changeset, validation, approval and release.

## **24. Drawing and GFC Register (FR-20)**

### **24.1 Drawing information**

The register shall include:

- Drawing identifier.
- Title.
- Discipline.
- Revision.
- Purpose of issue.
- Date of receipt.
- Review status.
- Vetting status.
- Approval status.
- GFC release date.
- Supersession status.
- Associated authoritative model revision.

### **24.2 Construction release validity**

The system shall identify the drawing or model release applicable to a particular construction activity at a particular time.

Work correctly executed against an applicable approved historical release shall not automatically become inadmissible merely because a later release supersedes it.

### **24.3 Superseded information**

Superseded information shall remain available historically but shall be clearly identified.

The system shall prevent unauthorised use of superseded releases for future construction where applicable.

### **24.4 Release notifications**

Affected field engineers and contractors shall receive relevant notifications when approved construction information changes.

The system shall support acknowledgement and identification of work potentially affected by a revised release.

## **25. Sample, approved make and quality management (FR-21)**

### **25.1 Sample and Approved Make Register**

The system shall maintain information concerning:

- Material or equipment category.
- Applicable specifications.
- Proposed make.
- Manufacturer.
- Sample submission.
- Test certificates.
- Technical review.
- Approval status.
- Restrictions and conditions.
- Validity period.
- Associated construction activities and asset elements.

### **25.2 Inspection and test plans**

The system shall progressively support configurable inspection and test plans, including:

- Inspection stages.
- Hold points.
- Witness points.
- Sampling requirements.
- Test procedures.
- Acceptance criteria.
- Responsible personnel.
- Supporting evidence.

### **25.3 Quality records**

Quality records may include:

- Concrete slump tests.
- Concrete strength tests.
- Reinforcement test certificates.
- Compaction tests.
- Material inspection records.
- Waterproofing tests.
- Pressure tests.
- Electrical testing.
- Other project-specific inspections.

### **25.4 Non-conformance and rectification**

The system shall support:

- Non-conformance identification.
- Classification.
- Supporting evidence.
- Responsible party.
- Proposed rectification.
- Engineering approval.
- Verification.
- Closure.

Where a quality requirement constitutes a contractual or safety-related prerequisite, affected certification or activity progression shall be controlled according to the applicable procedure.

# **PART VII — FIELD INFORMATION AND AS-BUILT VERIFICATION**

## **26. Field information capture (FR-22)**

### **26.1 Multiple sources of information**

The system shall support field information originating from:

- Manual measurements.
- Mobile devices.
- Photographs.
- Survey files.
- Total Stations.
- Digital levels.
- GNSS equipment.
- Laser scanning.
- Point clouds.
- Inspection reports.
- Laboratory test records.
- Other suitable instruments.

### **26.2 Progressive implementation**

Instrument integration shall be developed progressively.

It shall not constitute a prerequisite for initial adoption of the engineering information core, measurement workflows or construction management modules.

### **26.3 Instrument-assisted measurements**

Instrument observations shall identify, where applicable:

- Instrument identifier.
- Calibration information.
- Operator.
- Date and time.
- Setup or station reference.
- Coordinate reference system.
- Units.
- Raw observations.
- Processing methodology.
- Measurement uncertainty.
- Associated asset location.

### **26.4 Preservation of original observations**

Raw instrument observations shall be preserved separately from processed measurements.

Subsequent processing or corrections shall remain traceable.

### **26.5 Draft measurement generation**

Instrument-derived observations may generate draft MB entries.

These shall require appropriate professional verification before becoming certified measurements.

### **26.6 Design and as-built comparison**

The system shall identify differences between:

- Approved design geometry.
- Observed field geometry.
- Accepted construction tolerances.
- Approved deviations.
- Verified as-built information.

It shall assist in determining whether discrepancies require correction, engineering review, contractual approval or acceptance.

### **26.7 Optional telemetry**

SCADA, Internet of Things devices, environmental sensors and continuous monitoring systems may be integrated in subsequent development phases.

Their use shall not be mandatory.

## **27. Mobile and offline operation (FR-23)**

### **27.1 Field accessibility**

The system shall provide responsive mobile and browser-based interfaces for routine field operations.

Users shall be able to access relevant information without requiring full engineering authoring applications or high-performance CAD workstations.

### **27.2 Offline capabilities**

Authorised users shall be able to undertake selected operations without continuous network connectivity, including:

- Accessing downloaded approved information.
- Recording draft measurements.
- Capturing photographs.
- Preparing inspection records.
- Recording site observations.
- Preparing Technical Queries.

### **27.3 Synchronisation**

Offline records shall be synchronised through controlled transactions when connectivity becomes available.

The system shall detect duplicate submissions, stale information, conflicting modifications and changes in applicable approved releases.

### **27.4 Offline limitations**

The interface shall clearly distinguish locally recorded information from synchronised, verified and approved information.

Formal approval and financial operations shall follow the authentication and connectivity requirements of the applicable organisation.

# **PART VIII — ORGANISATIONAL RESPONSIBILITIES AND AUTHENTICATION**

## **28. Roles and delegated authority (FR-24)**

### **28.1 Role-based architecture**

The system shall support configurable role-based and attribute-based access control.

Organisational roles shall not be permanently embedded in the engineering information architecture.

A person may hold different roles on different projects, contracts or assets.

### **28.2 Indicative public works roles**

| Role                         | Indicative responsibilities                                                                             |
| ---------------------------- | ------------------------------------------------------------------------------------------------------- |
| Contractor                   | Submissions, measurements where permitted, Technical Queries, construction records and bill submissions |
| Junior Engineer (JE)         | Field verification, measurements, inspections, draft registers and site records                         |
| Assistant Engineer (AE)      | Measurement checking, engineering review and delegated approvals                                        |
| Executive Engineer (EE)      | Divisional responsibility, test-checking, technical and financial approvals within delegated powers     |
| Superintending Engineer (SE) | Higher-level technical review and delegated sanction                                                    |
| Chief Engineer (CE)          | Major technical decisions, policy exceptions and higher-level sanctions                                 |
| Design Wing                  | Engineering design, review and responses to Technical Queries                                           |
| Proof Consultant             | Independent technical verification within assigned scope                                                |
| Accounts Officer             | Financial scrutiny and accounting verification                                                          |
| Audit/Vigilance Officer      | Authorised examination of records and transaction history                                               |

The actual responsibilities shall be configured according to the relevant departmental provisions.

### **28.3 Private-sector roles**

Equivalent roles may include:

- Client or asset owner.
- Project lead.
- Architect.
- Structural engineer.
- Services engineer.
- Quantity surveyor.
- Construction manager.
- Site engineer.
- Quality engineer.
- Contractor.
- Independent technical reviewer.
- Contract administrator.
- Financial controller.

### **28.4 Object-level responsibility**

The system shall support responsibility and editing authority at appropriate levels, including:

- Asset.
- Discipline.
- Engineering system.
- Object.
- Parameter.
- Design decision.
- Construction activity.
- Contract.
- Measurement record.
- Approval transaction.

Different professionals may be responsible for different properties of the same engineering object.

For example, the architect may be responsible for spatial positioning requirements, the structural engineer for the load-bearing design and the quantity surveyor for contractual classification.

### **28.5 Segregation of duties**

The system shall support separation between preparation, checking, approval, financial authorisation and audit wherever required.

A user shall not acquire approval authority merely by having technical access to modify information.

### **28.6 Delegation and temporary authority**

The system shall support formally recorded delegations, acting appointments, leave arrangements and temporary project responsibilities.

Authority shall be evaluated according to the applicable role and delegation at the time of the transaction.

## **29. Professional approvals and electronic authentication (FR-25)**

### **29.1 Approval framework**

The system shall distinguish:

- Authentication of identity.
- Permission to perform an operation.
- Submission of information.
- Professional acceptance.
- Statutory approval.
- Financial sanction.
- Legally recognised electronic signature.

These shall not be treated as interchangeable concepts.

### **29.2 Configurable authentication methods**

The system shall progressively support:

- Secure authenticated sessions.
- Multi-factor authentication.
- Mobile OTP.
- Email OTP.
- Digital Signature Certificates (DSC).
- Recognised eSign services.
- Hardware-backed authentication.
- Organisation-approved identity providers.

The applicable authentication requirements shall be configurable by transaction type.

### **29.3 Authentication and signing policy**

| Transaction                        | Indicative mechanism                                       |
| ---------------------------------- | ---------------------------------------------------------- |
| Routine model editing              | Authenticated session                                      |
| Engineering commit                 | Authenticated identity and transaction record              |
| Technical Query submission         | Authenticated session                                      |
| Internal engineering review        | Recorded role-based acceptance                             |
| Consequential engineering approval | Configured additional authentication or signature          |
| Formal MB certification            | Applicable authorised signing mechanism                    |
| GFC release                        | Configured professional electronic approval or signature   |
| RA bill passing                    | Applicable financial and electronic signature requirements |
| Financial sanction                 | Legally and departmentally authorised mechanism            |

### **29.4 OTP limitations**

Ordinary OTP verification shall not automatically be represented as equivalent to a legally recognised digital signature.

Where recognised eSign services use OTP-based identity verification, the applicable electronic signature and document integrity requirements shall be satisfied through those services.

### **29.5 Binding approval to information**

Formal approval shall identify the exact information being approved.

For an engineering model release, this shall include the applicable model state or cryptographic digest and the approval scope.

Subsequent modifications shall not silently inherit the approval of materially different information.

### **29.6 Prohibition of misleading signature practices**

Scanned or pasted images of signatures may be retained as supporting historical documents but shall not be represented as cryptographically authenticated electronic signatures.

### **29.7 Accessible security**

The system shall avoid unnecessarily frustrating authentication practices.

Visual puzzle-based captchas shall not be the default security mechanism.

Appropriate alternatives shall include rate limiting, secure sessions, multi-factor authentication, abuse detection and accessible verification methods.

## **30. Auditability and accountability (FR-26)**

### **30.1 Transaction history**

The system shall maintain traceable histories of:

- Engineering modifications.
- Design decisions.
- Validation results.
- Approvals.
- Construction releases.
- Measurements.
- Contractual changes.
- Quality records.
- Bills.
- Payment reconciliation.
- Administrative configuration changes.

### **30.2 Tamper-evident records**

Approved records shall be protected through appropriate combinations of:

- Append-only transaction histories.
- Cryptographic hashing.
- Digital signatures.
- Access controls.
- Independent log retention.
- Trusted timestamps where required.
- Backup and restoration procedures.

An append-only database alone shall not be considered sufficient evidence of tamper resistance.

### **30.3 Financial lineage**

The system shall provide traceability from payable amounts to their underlying approved contractual and engineering information.

### **Illustrative audit trail for a construction payment**

01

Approved engineering release

02

Agreement BOQ and contractual provisions

03

Executed construction activity

04

Field measurement and evidence

05

Checked and certified measurement

06

Applicable rate and deviation sanction

07

Approved RA bill

08

Authorised payment and reconciliation

The exact evidence chain shall depend on the contract and applicable payment mechanism.

### **30.4 Audit access**

Authorised audit personnel shall be able to:

- Inspect historical records.
- Trace approvals.
- Compare revisions.
- Review measurement calculations.
- Examine financial lineage.
- Export relevant evidence.
- Identify missing authorisations.
- Review corrections and reversals.

Read-only audit access shall not imply unrestricted access to unrelated confidential information.

### **30.5 CVC and CAG requirements**

The system shall facilitate preparation and examination of records relevant to applicable Central Vigilance Commission, Comptroller and Auditor General and departmental audit requirements.

Formal claims of compliance shall require evaluation against the actual applicable requirements.

The software shall not claim CVC or CAG certification merely because it maintains digital audit logs.

# **PART IX — INTEROPERABILITY AND EXISTING SYSTEM INTEGRATION**

## **31. Open interoperability framework (FR-27)**

### **31.1 Fundamental requirement**

Interoperability shall be a native architectural capability rather than an optional export feature.

The system shall permit independent applications to read, create, modify, validate and exchange supported engineering information through documented open interfaces.

### **31.2 Interoperability profiles**

| Profile               | Supported purpose                                |
| --------------------- | ------------------------------------------------ |
| Viewing               | Access and display engineering information       |
| Geometry exchange     | Transfer geometry and spatial information        |
| Semantic exchange     | Transfer objects, properties and relationships   |
| Parametric exchange   | Transfer editable modelling behaviour            |
| Analytical exchange   | Transfer engineering analysis inputs and results |
| Construction exchange | Transfer activities, measurements and progress   |
| Contractual exchange  | Transfer BOQ, rates, bills and approvals         |
| Transaction exchange  | Transfer commits and engineering changesets      |

Applications shall declare the profiles and specification versions they support.

### **31.3 Supported standards and formats**

The system shall provide an extensible adapter architecture for relevant formats and standards, including:

- IFC 4.x.
- Future IFC versions where appropriate.
- Native OEIS representations.
- STEP.
- BCF.
- IDS.
- JSON.
- XML.
- CSV.
- Spreadsheet formats.
- Open geospatial formats.
- Engineering analytical formats.
- Survey data formats.
- Other applicable local or international standards.

Support for a format shall identify the actual capabilities implemented; listing a format shall not imply complete lossless interchange.

### **31.4 Indian and international open standards**

The system shall permit configurable selection of applicable open information and exchange standards.

Indian-specific information requirements shall be supported without requiring their replacement by international classifications.

Where multiple standards describe related concepts, semantic mappings shall be explicitly defined and versioned.

### **31.5 Information preservation**

Exchange operations shall identify:

- Fully preserved information.
- Transformed information.
- Approximated information.
- Unsupported information.
- Omitted information.
- Conflicting information.

An exchange fidelity report shall be available to authorised users.

## **32. Application Programming Interfaces (FR-28)**

### **32.1 Open API requirements**

The system shall provide publicly documented APIs for supported operations, including:

- Asset and object queries.
- Parameter retrieval.
- Geometry retrieval.
- Dependency queries.
- Changeset submission.
- Validation.
- Approval workflows.
- Model history.
- Quantity extraction.
- Measurement records.
- Construction activities.
- Contractual information.
- Document associations.
- External system synchronisation.

### **32.2 API independence**

The API specification shall not require use of a particular programming language, operating system or graphical application.

Reference client libraries may be provided for commonly used development environments.

### **32.3 Transaction safety**

External applications shall not bypass the authoritative transaction, validation or approval mechanisms.

API-based model modifications shall follow the same engineering governance requirements as modifications submitted through the reference graphical interface.

### **32.4 Integration mechanisms**

The system shall support suitable combinations of:

- Request-response APIs.
- Bulk data exchange.
- Event notifications.
- Webhooks.
- Asynchronous processing.
- Structured file exchange.
- Read-only data services.
- Controlled data import and export.

### **32.5 Integration reliability**

Integration mechanisms shall provide error handling, retry management, idempotency where applicable, reconciliation and traceable external transaction identifiers.

## **33. Integration with Indian government platforms (FR-29)**

### **33.1 Objective**

BOAS-WS shall investigate and support integration with existing government engineering, works management and financial systems wherever technically, legally and institutionally feasible.

The existence of an established departmental system shall not require BOAS-WS to duplicate its functionality unnecessarily.

However, the BOAS-WS core shall remain capable of independent operation where external integration is unavailable.

### **33.2 Target platforms**

| Existing platform                         | Potential integration scope                                   |
| ----------------------------------------- | ------------------------------------------------------------- |
| CPWD ERP / e-NIRMIT                       | Agreement information, DSR, MB, RA bills and approval status  |
| Public Financial Management System (PFMS) | Authorised financial information and payment reconciliation   |
| Indian Railways IR-WCMS                   | Contracts, measurements, bills and works management           |
| NHAI Data Lake                            | Project identifiers, chainage, milestones and progress        |
| IGCAR Works Contract Management System    | Measurements, contractual changes, billing and payment status |
| State departmental ERP systems            | Applicable works management and financial information         |
| Government procurement systems            | Tender, agreement and procurement references                  |

### **33.3 Integration feasibility assessment**

Each proposed integration shall undergo an assessment covering:

- System ownership.
- Operational status.
- Documented architecture.
- Source-code availability.
- Applicable software licence.
- API availability.
- Data exchange formats.
- Authentication requirements.
- Institutional permissions.
- Data protection.
- Integration costs.
- Field-level adoption.
- Existing authoritative records.
- Potential duplication of functionality.

### **33.4 Current baseline of verified information**

The preceding review established the following preliminary position.

| Platform            | Open-source availability | Publicly identifiable integration capability     |
| ------------------- | ------------------------ | ------------------------------------------------ |
| CPWD ERP / e-NIRMIT | Not verified             | External API access not established              |
| PFMS                | Not verified             | Documented API framework exists                  |
| IR-WCMS             | Not verified             | External API access not established              |
| NHAI Data Lake      | Not verified             | Data Lake-specific external APIs not established |
| IGCAR WCMS          | Not verified             | External API access not established              |

Documented deployment or expansion exists for these systems, but independently validated field-level productivity improvements were not established for every platform.

These findings shall constitute integration discovery inputs, not assumptions of guaranteed compatibility.

### **33.5 Integration priority**

Where suitable interfaces exist, integration shall be preferred over repeated manual entry.

Where an existing system does not provide accessible interfaces, BOAS-WS shall support appropriate structured exports and controlled reconciliation.

Unauthorised access, database manipulation or unsupported circumvention of external system controls shall not be permitted.

### **33.6 Government open technology initiatives**

The project shall investigate applicable Government of India policies and infrastructure concerning:

- Adoption of open-source software.
- Collaborative development of government applications.
- Open APIs.
- OpenForge.
- API Setu.

These initiatives may facilitate institutional collaboration without becoming dependencies for independent technology development.

### **33.7 Avoidance of competing authoritative records**

Where BOAS-WS integrates with an existing departmental system, the authoritative responsibility for each category of information shall be explicitly defined.

For example:

| Information                                   | Indicative authoritative responsibility     |
| --------------------------------------------- | ------------------------------------------- |
| Engineering intent and parametric information | BOAS-WS asset repository                    |
| Approved contract record                      | Designated contractual system               |
| Certified measurement                         | Department-designated measurement authority |
| Financial sanction                            | Authorised financial or departmental system |
| Payment execution                             | Authorised financial platform               |
| Engineering and financial relationship        | BOAS-WS or agreed integration service       |

The final allocation shall be determined by the participating organisation.

A single authoritative asset model does not require BOAS-WS to become the sole authoritative database for every unrelated institutional transaction.

# **PART X — ASSET LIFECYCLE MANAGEMENT**

## **34. As-built information and handover (FR-30)**

### **34.1 As-built representation**

The system shall support gradual development of verified as-built information during construction.

As-built information shall identify:

- Accepted physical configuration.
- Installed materials.
- Equipment and components.
- Approved deviations.
- Verified field geometry.
- Relevant test results.
- Concealed work records.
- Responsible professionals.
- Supporting evidence.

### **34.2 Handover requirements**

The system shall support generation of an open asset handover package containing applicable:

- Authoritative engineering information.
- Parametric model.
- Verified as-built representation.
- Engineering decisions.
- Drawings.
- Material specifications.
- Equipment details.
- Warranties.
- Maintenance instructions.
- Inspection and test records.
- Applicable operating information.

### **34.3 Long-term accessibility**

The asset owner shall be able to retain and access handover information without requiring continued subscriptions to the original authoring applications.

## **35. Operation, maintenance and digital twins (FR-31)**

The system architecture shall support future extension to:

- Asset inventories.
- Periodic inspections.
- Maintenance schedules.
- Condition assessments.
- Repair records.
- Alterations.
- Rehabilitation.
- Structural health monitoring.
- Equipment replacement.
- Operational data.
- Digital twins.
- Decommissioning.

Lifecycle information shall remain associated with the persistent identities of the relevant physical assets and components.

These capabilities shall be progressively developed after establishment of the engineering information foundation.

# **PART XI — NON-FUNCTIONAL REQUIREMENTS**

## **36. Usability and professional accessibility (NFR-01)**

### **36.1 Product-specific training minimisation**

Routine engineering, field and departmental workflows shall be designed to minimise the need for product-specific training.

Professionals familiar with established procedures shall be able to use corresponding digital workflows with minimal interface-specific instruction.

### **36.2 Departmental training**

Training concerning:

- Measurement procedures.
- Record correction.
- Approval responsibility.
- Digital record integrity.
- Engineering accountability.
- Electronic certification.

shall be treated primarily as professional or departmental training rather than as training in the operation of a particular vendor's software.

### **36.3 Advanced authoring**

Complex parametric authoring, analytical modelling and specialised engineering functionality may require appropriate technical training.

The objective shall be to minimise unnecessary software complexity, not to eliminate the need for engineering knowledge.

### **36.4 Familiar user interfaces**

The system shall support interfaces appropriate to professional responsibilities, including:

- Engineering model views.
- Conventional drawing views.
- Register-based views.
- Spreadsheet-like tables.
- Construction activity views.
- Financial summaries.
- Geographic views.
- Mobile field interfaces.

### **36.5 Progressive information disclosure**

Users shall be presented with information relevant to their responsibilities.

Internal implementation terminology, exchange schemas and technical transaction mechanisms shall not unnecessarily burden routine users.

### **36.6 Accessibility**

Interfaces shall progressively support keyboard accessibility, readable typography, suitable contrast, scalable layouts and accessible authentication.

## **37. Performance and hardware requirements (NFR-02)**

### **37.1 Lean client architecture**

Routine review, measurement, register and approval operations shall be accessible using standard departmental computers, laptops and mobile devices.

High-performance hardware shall be required only where justified by complex authoring, geometry processing or engineering analysis.

### **37.2 Performance architecture**

The system shall support appropriate:

- Incremental model loading.
- Level-of-detail representations.
- Geometry caching.
- Dependency-based regeneration.
- Spatial indexing.
- Background processing.
- Selective information retrieval.
- Large-model partitioning.

### **37.3 Provisional performance targets**

The following shall serve as initial engineering targets for a defined reference hardware and test dataset.

| Operation                                             | Provisional target                                               |
| ----------------------------------------------------- | ---------------------------------------------------------------- |
| Routine register retrieval                            | Within 2 seconds                                                 |
| Routine measurement entry acknowledgement             | Within 2 seconds                                                 |
| Initial usable view of a small building model         | Within 5 seconds                                                 |
| Selection of a loaded model element                   | Within 0.5 seconds                                               |
| Retrieval of associated measurement records           | Within 2 seconds                                                 |
| Simple parametric modification and local regeneration | Within 2 seconds                                                 |
| Complex validation or analysis                        | Progress indication and asynchronous execution where appropriate |

These targets shall be refined through benchmark testing.

They shall not be interpreted as guarantees for arbitrary model sizes, hardware configurations or network conditions.

### **37.4 Scalability**

The system shall progressively support small individual projects, institutional projects and major infrastructure programmes.

Performance benchmarks shall explicitly identify dataset size, object count, geometry complexity, hardware, concurrent users and network conditions.

## **38. Security and privacy (NFR-03)**

### **38.1 Security architecture**

The system shall adopt security-by-design principles.

Security provisions shall include:

- Secure communications.
- Authentication.
- Least-privilege access.
- Role and responsibility enforcement.
- Secure credential storage.
- Encryption where appropriate.
- Input validation.
- Session management.
- Protection against unauthorised modification.
- Security monitoring.
- Vulnerability management.

### **38.2 Confidential information**

The system shall protect applicable:

- Personal information.
- Commercial information.
- Tender information.
- Contractor financial records.
- Unreleased engineering information.
- Sensitive infrastructure information.
- Restricted government or defence-related information.

Open software and open specifications shall not imply unrestricted public access to project data.

### **38.3 Project isolation**

The system shall prevent unauthorised information exchange between projects, organisations and deployment environments.

### **38.4 Software supply-chain integrity**

The project shall maintain appropriate controls over:

- Third-party dependencies.
- Software licences.
- Dependency vulnerabilities.
- Reproducible builds where practicable.
- Signed releases.
- Software bills of materials.
- Security updates.

### **38.5 Security testing**

The system shall undergo appropriate security testing before use for authoritative statutory or financial transactions.

## **39. Reliability and information integrity (NFR-04)**

### **39.1 Transaction integrity**

The system shall preserve consistent authoritative information in the event of:

- Failed regeneration.
- Interrupted synchronisation.
- Concurrent changes.
- Application failure.
- Network interruption.
- Integration failure.
- Partial external submissions.

### **39.2 Backup and recovery**

Deployments shall support:

- Scheduled backups.
- Verified restoration.
- Historical model recovery.
- Database recovery.
- Document recovery.
- Recovery of approval and audit information.

Recovery point and recovery time objectives shall be specified for each production deployment.

### **39.3 Validation of historical information**

Historical model states shall remain interpretable following software and specification upgrades.

Migration shall preserve supported engineering semantics and transaction history.

### **39.4 Failure transparency**

The system shall explicitly report failed, incomplete, stale or invalidated operations.

Unverified information shall not silently acquire an approved status.

## **40. Data sovereignty and deployment (NFR-05)**

### **40.1 Deployment options**

BOAS-WS shall support deployment configurations including:

- Individual local installations.
- Local-area-network installations.
- Organisation-managed servers.
- On-premises infrastructure.
- Indian government cloud infrastructure where required.
- Independently selected cloud providers.
- Offline and restricted-network environments.

### **40.2 Freedom from mandatory external services**

Core engineering functionality shall not require compulsory connection to a foreign commercial cloud or proprietary licensing service.

Optional external services may be used where selected by the organisation.

### **40.3 Data ownership**

Asset information shall remain under the control of its lawful owner and authorised participants.

Complete export and migration facilities shall be provided.

### **40.4 Exit procedures**

Organisations shall be able to discontinue use of a BOAS-WS implementation without losing access to their supported engineering information.

The project shall provide documented migration and archival procedures.

## **41. Maintainability and extensibility (NFR-06)**

The system shall use modular architecture with documented interfaces between its major subsystems.

Development shall support:

- Automated testing.
- Continuous integration.
- Code review.
- Version-controlled schemas.
- Modular replacement.
- Documented extensions.
- Backward compatibility policies.
- Data migrations.
- Public issue tracking.
- Technical documentation.

Organisation-specific changes shall preferably be implemented through configuration, adapters or extensions rather than incompatible modifications to the core information specification.

## **42. Internationalisation and localisation (NFR-07)**

The system shall support:

- Configurable terminology.
- Regional languages.
- Unicode text.
- Indian number formatting.
- Configurable date formats.
- Configurable currencies.
- SI units.
- Controlled unit conversion.
- Organisation-specific document formats.
- Local and international engineering standards.

Internal calculations shall maintain explicit dimensional consistency regardless of displayed units.

# **PART XII — PROPOSED OPEN-SOURCE TECHNOLOGY STACK**

## **43. Reference implementation components**

The following technologies shall be investigated as candidates for the reference implementation.

Their inclusion shall remain subject to technical evaluation, licensing review and benchmark testing.

| Layer                                  | Candidate technologies                               |
| -------------------------------------- | ---------------------------------------------------- |
| Relational information management      | PostgreSQL                                           |
| Spatial information                    | PostGIS                                              |
| Engineering geometry                   | Open CASCADE Technology                              |
| Parametric authoring reference         | FreeCAD                                              |
| IFC processing and geometry extraction | IfcOpenShell                                         |
| IFC-native modelling reference         | Bonsai                                               |
| Structural analysis                    | OpenSees, CalculiX and other suitable open solvers   |
| Engineering design integration         | Osdag and other compatible design tools              |
| Construction scheduling                | OpenProject or a dedicated activity network engine   |
| Web-based visualisation                | Open-source browser geometry and rendering libraries |
| Source and specification management    | Git                                                  |
| Engineering rule representation        | Documented declarative rules and expression engines  |
| Field and management interfaces        | Responsive open web technologies                     |

### **43.1 Technology selection principles**

Selection shall be based on:

- Technical suitability.
- Numerical reliability.
- Active maintenance.
- Licence compatibility.
- Portability.
- Performance.
- Extensibility.
- Community support.
- Independence from proprietary dependencies.

### **43.2 Geometry and constraint technology**

The project shall reuse suitable geometry kernels and constraint solvers wherever possible.

Developing a new geometry kernel from first principles shall not be an initial requirement unless existing technologies are demonstrated to be fundamentally inadequate.

### **43.3 Database technology**

PostgreSQL and PostGIS may provide the foundation for transactional, relational and spatial information.

However, the open engineering information specification shall remain independent of a particular database product.

Parametric behaviour, semantic merging and engineering constraints shall be explicitly implemented rather than assumed to arise automatically from database technology.

### **43.4 Git and engineering version control**

Git shall be used where appropriate for source code, specifications, tests, documentation and suitable engineering artefacts.

The authoritative engineering transaction system shall not depend on conventional line-based text merging for geometric or semantic conflict resolution.

A dedicated semantic transaction mechanism shall be developed.

### **43.5 Open-source licence strategy**

The project shall adopt suitable recognised open-source licences for software components and an appropriate open licence for specifications and documentation.

The final licence selection shall consider:

- Compatibility with reused software.
- Independent implementations.
- Commercial participation.
- Protection against appropriation of shared improvements.
- Long-term ecosystem development.

A definitive licence combination shall be selected following a structured compatibility assessment.

# **PART XIII — DEVELOPMENT AND IMPLEMENTATION STRATEGY**

## **44. Development philosophy**

BOAS-WS shall follow progressive implementation of a coherent architecture.

The project shall avoid both extremes:

- Attempting to deliver every engineering and construction functionality in the first release.
- Developing a conventional billing or BIM application first and indefinitely postponing the fundamental architectural innovation.

The initial product shall demonstrate the essential technology and its practical benefits together.

## **45. First demonstrable product**

### **45.1 Demonstrator scope**

The first demonstrable product shall implement a limited but complete vertical workflow for a simple RCC framed building.

The demonstrator shall include:

- A small parametric engineering model.
- Common grids and storey levels.
- Structural and architectural representations.
- Selected services elements.
- Structural analytical information.
- Engineering changesets.
- Semantic difference and merge.
- Automated coordination checks.
- Model-derived drawings or schedules.
- Construction activity relationships.
- BOQ mapping.
- Model-assisted measurements.
- Draft RA bill generation.

It shall demonstrate the fundamental architecture rather than merely reproduce conventional modelling and billing functionality.

### **45.2 Proposed reference building**

An illustrative reference project may comprise a two-storey RCC framed institutional building with:

- Isolated footings.
- Columns.
- Beams.
- Slabs.
- Masonry infill.
- Door and window openings.
- Selected services routing.
- Basic surface finishes.

The precise geometry and engineering scope shall be selected to expose meaningful parametric dependencies and multidisciplinary conflicts without unnecessary modelling complexity.

### **45.3 Demonstration scenario**

The following workflow shall be demonstrated.

### **First vertical technology demonstrator**

1. **Create the asset**

   Define grids, levels and parametric structural and architectural objects.
2. **Generate discipline representations**

   Structural and services professionals access the same authoritative information.
3. **Perform engineering analysis**

   Generate an analytical representation and retain engineering decisions and results.
4. **Propose a multidisciplinary change**

   Modify a grid, column, beam or level through a working copy.
5. **Detect and resolve impacts**

   Identify geometric conflicts, invalidated analyses and affected professionals.
6. **Approve and merge**

   Integrate accepted changes into a new authoritative baseline.
7. **Generate documentation and quantities**

   Regenerate drawings, schedules and associated quantity information.
8. **Associate construction activities and BOQ**

   Link engineering objects to execution and contractual requirements.
9. **Record and verify measurements**

   Prepare model-assisted draft MB entries and verify actual execution.
10. **Generate a draft RA bill**

    Produce a traceable draft bill using verified quantities and contractual rates.

### **45.4 Minimum demonstrator success**

The demonstrator shall establish that the system can integrate engineering modifications and associated construction information without requiring separate authoritative discipline models.

## **46. Prioritisation of development requirements**

| Capability                                 | Priority                        |
| ------------------------------------------ | ------------------------------- |
| Open engineering information specification | Foundational                    |
| Persistent engineering object identities   | Foundational                    |
| Single authoritative model                 | Foundational                    |
| Parametric definitions and dependencies    | Foundational                    |
| Geometry regeneration                      | Foundational                    |
| Semantic commits and differences           | Foundational                    |
| Controlled semantic merge                  | Foundational                    |
| Continuous multidisciplinary coordination  | Foundational                    |
| Open authoring interface                   | Initial demonstrator            |
| Basic analytical representation            | Initial demonstrator            |
| Selected engineering validation rules      | Initial demonstrator            |
| Model-derived drawings and schedules       | Initial demonstrator            |
| Construction activity associations         | Initial demonstrator            |
| BOQ and measurement linkage                | Initial demonstrator            |
| Draft Measurement Book                     | Initial demonstrator            |
| Draft RA bill                              | Initial demonstrator            |
| Formal departmental signing                | Before authoritative deployment |
| Detailed reinforcement and BBS             | Progressive                     |
| Advanced structural analysis integration   | Progressive                     |
| Construction scheduling                    | Progressive                     |
| Departmental ERP integration               | Progressive, subject to access  |
| Direct instrument communication            | Subsequent                      |
| Advanced field monitoring                  | Subsequent                      |
| Comprehensive lifecycle management         | Subsequent                      |
| SCADA and digital twins                    | Subsequent                      |

The deferred implementation of a module shall not justify excluding its essential information relationships from the foundational architecture.

## **47. Indicative development roadmap**

### **Phase 0**

0–3 months

**Research and architectural specification**

Establish the initial information schema, modelling semantics, representative use cases, technology benchmarks and governance arrangements.

### **Phase 1**

3–9 months

**Core technology proof of concept**

Demonstrate persistent identities, parametric dependencies, regeneration, semantic differences, restricted semantic merging and continuous coordination.

### **Phase 2**

9–15 months

**Integrated building demonstrator**

Connect authoring, analytical information, drawings, quantities, construction activities, measurements and draft billing.

### **Phase 3**

15–24 months

**Controlled project pilots**

Test the technology on institutional, private-sector and willing public works projects. Undertake interoperability, security and usability assessments.

### **Phase 4**

24+ months

**Production readiness and ecosystem development**

Extend engineering capabilities, statutory modules, formal approvals, external integrations, independent implementations and infrastructure support.

Indicative research and development planning assumptions. Progression shall depend on achieving technical acceptance criteria rather than elapsed time alone.

### **47.1 Phase transition requirements**

A development phase shall not be considered complete solely because the scheduled period has expired.

Progression shall require demonstrated functionality, documented limitations, successful testing and resolution of critical architectural risks.

## **48. Research and development work packages**

The project may be organised into independently manageable but coordinated research work packages.

| WP    | Research and development area                                 |
| ----- | ------------------------------------------------------------- |
| WP-01 | Open Engineering Information Specification                    |
| WP-02 | Engineering object identity and semantic relationships        |
| WP-03 | Parametric geometry and constraint representation             |
| WP-04 | Dependency management and regeneration                        |
| WP-05 | Semantic version control and merging                          |
| WP-06 | Continuous multidisciplinary coordination                     |
| WP-07 | Structural analytical information and solver interoperability |
| WP-08 | IFC-compatible parametric exchange                            |
| WP-09 | Drawing and schedule generation                               |
| WP-10 | Machine-readable measurement rules                            |
| WP-11 | DSR/SSR and contractual information libraries                 |
| WP-12 | Construction activity and scheduling architecture             |
| WP-13 | Measurement Book and billing workflows                        |
| WP-14 | Government and commercial system integration                  |
| WP-15 | Field information and instrument integration                  |
| WP-16 | Authentication, signatures and auditability                   |
| WP-17 | Independent conformance testing                               |
| WP-18 | Usability, benchmarking and adoption research                 |

Each work package shall produce publicly documented outputs wherever permitted by security, privacy and intellectual property requirements.

Academic institutions may undertake individual work packages without assuming responsibility for the entire software ecosystem.

# **PART XIV — VERIFICATION, VALIDATION AND ACCEPTANCE**

## **49. Technical acceptance criteria**

### **49.1 Single-model integrity**

**AC-01:** Architecture, structure and selected services representations shall reference common persistent engineering objects.

Modifying a common approved object shall update or invalidate its affected representations without requiring independent manual edits to multiple authoritative models.

### **49.2 Parametric regeneration**

**AC-02:** Changing a structural grid or storey level shall regenerate dependent supported geometry.

The system shall preserve relevant engineering relationships and report regeneration failures.

### **49.3 Parametric exchange**

**AC-03:** A supported parametric model shall survive an open export-import cycle with its applicable parameters, constraints, features and dependencies preserved.

For full interoperability acceptance, this shall subsequently be demonstrated using independently implemented compatible applications.

### **49.4 Independent parallel engineering changes**

**AC-04:** Two professionals shall be able to work from a common baseline and submit compatible changes independently.

The system shall integrate compatible changes without requiring recreation of either professional's work.

### **49.5 Conflicting engineering changes**

**AC-05:** Incompatible changes to a common parameter, dependency or affected geometry shall be detected.

The conflicting information shall not silently become authoritative.

### **49.6 Continuous coordination**

**AC-06:** A proposed structural modification intersecting a services element shall trigger an appropriate coordination issue.

The issue shall be routed to the responsible professionals before authoritative integration where required by the configured policy.

### **49.7 Engineering reproducibility**

**AC-07:** A supported structural analytical model shall be exportable with sufficient engineering information for independent analysis.

Results shall be compared within specified numerical tolerances.

### **49.8 Analysis invalidation**

**AC-08:** Modification of an engineering parameter affecting an accepted structural analysis shall invalidate or require review of the affected analysis results.

### **49.9 Derived documentation**

**AC-09:** Changes to supported engineering objects shall propagate to associated quantities, schedules and generated documentation, or explicitly identify information requiring manual review.

### **49.10 Quantity separation**

**AC-10:** The system shall independently maintain design, contractual, executed, certified and payable quantities.

Changing a design quantity shall not automatically increase contractual payment entitlement.

### **49.11 Measurement integrity**

**AC-11:** Model-assisted draft measurements shall remain distinguishable from professionally certified measurements.

### **49.12 Billing integrity**

**AC-12:** The system shall generate an accurate draft bill from a defined test agreement and certified measurement dataset.

Unauthorised duplicate billing shall be detected.

### **49.13 Historical release integrity**

**AC-13:** Introduction of a new construction release shall not destroy historical evidence of work authorised under a previously applicable release.

### **49.14 Professional authority**

**AC-14:** Unauthorised users shall be prevented from formally approving information outside their assigned authority.

### **49.15 Audit reconstruction**

**AC-15:** An authorised reviewer shall be able to reconstruct the engineering and contractual history associated with a selected measurement or bill.

### **49.16 Offline synchronisation**

**AC-16:** Supported offline field records shall synchronise without silent duplication or loss of conflicting information.

### **49.17 Data portability**

**AC-17:** A complete supported project information package shall be exportable without proprietary software dependency or mandatory external subscription.

### **49.18 Configurability**

**AC-18:** The same core application shall support at least two distinct organisational terminology and approval configurations without modifying its fundamental engineering schema.

### **49.19 Independent partial adoption**

**AC-19:** A user shall be able to obtain practical measurement, quantity or construction-management benefits without requiring every project participant to use BOAS-WS.

### **49.20 Integration independence**

**AC-20:** Failure or unavailability of an external departmental system shall not corrupt the authoritative engineering repository or prevent unrelated local engineering operations.

## **50. Test strategy**

The project shall maintain test suites covering:

| Test category         | Purpose                                           |
| --------------------- | ------------------------------------------------- |
| Schema tests          | Validate information structures                   |
| Geometry tests        | Verify geometric operations                       |
| Constraint tests      | Verify parametric behaviour                       |
| Dependency tests      | Verify change propagation                         |
| Transaction tests     | Verify commit and merge integrity                 |
| Conflict tests        | Verify semantic and geometric conflict detection  |
| Analytical benchmarks | Verify engineering analysis exchange              |
| Numerical tests       | Evaluate tolerances and reproducibility           |
| Quantity tests        | Verify measurement calculations                   |
| Contractual tests     | Verify rates, deductions and entitlements         |
| Security tests        | Verify authentication and access control          |
| Integration tests     | Verify application and external system interfaces |
| Performance tests     | Evaluate scalability and response times           |
| Usability tests       | Evaluate routine professional workflows           |
| Recovery tests        | Verify backup and restoration                     |

Reference engineering datasets shall include normal cases, boundary cases, invalid inputs, conflicting changes and historical revision scenarios.

## **51. Adoption and economic validation**

### **51.1 Fundamental success criterion**

The ultimate measure of success shall not be the number of models created, software installations or government directives issued.

Success shall be measured by demonstrated engineering and construction benefits.

### **51.2 Evaluation methodology**

Pilot deployments shall establish a baseline using actual existing workflows.

Where practicable, equivalent tasks shall be compared using:

- Conventional paper and spreadsheet procedures.
- Existing commercial BIM workflows.
- Existing departmental digital systems.
- BOAS-WS workflows.

The comparison shall control for project complexity, information requirements, user experience and scope of functionality.

### **51.3 Proposed pilot indicators**

| Indicator                                            | Evaluation objective            |
| ---------------------------------------------------- | ------------------------------- |
| Engineering authoring time                           | Productivity                    |
| Time required to integrate multidisciplinary changes | Coordination efficiency         |
| Time spent in routine coordination meetings          | Reduction of avoidable overhead |
| Duplicate engineering information                    | Information consistency         |
| Parametric information lost during exchange          | Interoperability                |
| Drawing and schedule inconsistencies                 | Documentation reliability       |
| Time required to prepare measurement records         | Construction administration     |
| Time required to prepare RA bills                    | Contract administration         |
| Returned or corrected bills                          | Information quality             |
| Quantity disputes                                    | Contractual effectiveness       |
| Product-specific training time                       | Accessibility                   |
| Software and integration expenditure                 | Economic viability              |
| User willingness to continue using the platform      | Voluntary adoption              |

### **51.4 Illustrative pilot targets**

Proposed research targets to be validated against real projects; not predicted or established results.

# **50%**

Reduction in avoidable duplicate information entry

# **30%**

Reduction in measurement and bill preparation time

# **50%**

Reduction in manual model federation effort for supported workflows

# **100%**

Traceability of approved pilot engineering transactions

# **100%**

Preservation of information within the tested parametric exchange profile

# **0**

Mandatory proprietary subscriptions for the open reference workflow

### **51.5 Total Cost of Ownership**

Evaluation shall include:

- Initial development.
- Software licensing.
- Hardware.
- Deployment.
- Customisation.
- Integration.
- Training.
- Maintenance.
- Security.
- Migration.
- Support.
- Productivity.
- Cost of avoidable rework.
- Long-term information accessibility.

The project shall not assume that open-source software is automatically less expensive in every deployment.

### **51.6 Voluntary adoption test**

A meaningful indicator of market demand shall be whether professionals and organisations choose to continue using the system after a pilot when they remain free to return to existing methods.

Institutional willingness to contribute resources, maintain integrations or pay for professional support shall provide additional evidence of practical demand.

# **PART XV — GOVERNANCE, SUSTAINABILITY AND RISK MANAGEMENT**

## **52. Open technology governance**

### **52.1 Governance objectives**

BOAS-WS shall be developed as a sustainable open technological ecosystem rather than a software project dependent upon a single institution, individual or commercial organisation.

Governance shall protect:

- Openness of the engineering specification.
- Technical integrity.
- Independent implementation.
- Backward compatibility.
- Professional responsibility.
- Long-term information accessibility.
- Transparent decision-making.

### **52.2 Proposed governance structure**

| Body                             | Responsibility                                      |
| -------------------------------- | --------------------------------------------------- |
| Technical Steering Committee     | Overall architecture and technical direction        |
| Engineering Domain Committee     | Engineering practices, semantics and validation     |
| Open Specification Working Group | Schema development and interoperability             |
| Public Works Working Group       | Departmental procedures and contractual workflows   |
| Software Maintainers             | Reference implementation and software quality       |
| Independent Validation Group     | Conformance, numerical and engineering verification |
| Industry Advisory Group          | Practical requirements and adoption feedback        |
| Security and Governance Group    | Security, licensing and information governance      |

These bodies represent proposed functions rather than a mandatory organisational hierarchy for the initial research phase.

### **52.3 Specification development process**

Changes to the open specification shall follow a documented process covering:

1. Identification of a requirement.
2. Publication of a technical proposal.
3. Engineering and software review.
4. Evaluation of compatibility implications.
5. Reference implementation.
6. Conformance testing.
7. Approval.
8. Publication and migration guidance.

### **52.4 Independent implementations**

The project shall actively encourage independent compatible implementations.

The existence of competing applications implementing the same open specification shall be regarded as evidence of ecosystem success rather than a threat to the reference application.

## **53. Role of academic institutions**

### **53.1 Core technology development**

Engineering institutions shall be encouraged to contribute to:

- Computational geometry.
- Engineering information models.
- Parametric modelling.
- Geometric constraint solving.
- Semantic version control.
- Numerical analysis.
- Open engineering standards.
- Automated design verification.
- Construction measurement technology.
- Engineering data interoperability.
- Human-computer interaction.
- Construction productivity research.

### **53.2 Multidisciplinary collaboration**

Development shall encourage collaboration between:

- Civil engineering.
- Structural engineering.
- Architecture.
- Mechanical engineering.
- Electrical engineering.
- Computer science.
- Information technology.
- Construction management.
- Mathematics.
- Public administration and contractual specialists.

### **53.3 Education and research**

BOAS-WS may provide a common platform for undergraduate projects, postgraduate research, doctoral research, consultancy and continuing professional education.

Students shall be able to investigate and contribute to the underlying engineering technology rather than remain exclusively consumers of commercial applications.

### **53.4 Institutional independence**

Academic collaboration with commercial software organisations shall be permissible where beneficial.

However, such collaboration shall not confer control over the open specification, restrict competing implementations or compromise the project's technological independence.

## **54. Ecosystem and economic sustainability**

### **54.1 Commercial participation**

The open-source nature of BOAS-WS shall not preclude commercial participation.

An ecosystem may develop around:

- Engineering applications.
- Specialised authoring tools.
- Implementation services.
- Technical support.
- Hosting.
- Customisation.
- Training.
- Engineering consultancy.
- Data migration.
- Integration services.
- Validation and certification services.

### **54.2 Open infrastructure and competitive applications**

Core engineering information standards and essential exchange mechanisms shall remain open.

Organisations shall remain free to select competing compatible applications and service providers.

### **54.3 Funding mechanisms**

Possible funding mechanisms include:

- Academic research grants.
- Industry contributions.
- Institutional partnerships.
- Collaborative open-source development.
- Professional association participation.
- Paid implementation services.
- Public-interest technology funding.
- Commercial ecosystem contributions.

Government funding may accelerate development but shall not constitute a prerequisite for technological usefulness or voluntary adoption.

### **54.4 Long-term maintenance**

A sustainable maintenance framework shall address:

- Software defects.
- Security vulnerabilities.
- Changes in standards.
- New engineering requirements.
- Regulatory changes.
- Specification evolution.
- Compatibility testing.
- Documentation.
- Community support.

## **55. Risks and mitigation strategies**

| ID   | Risk                                                                       | Significance | Proposed mitigation                                                                                           |
| ---- | -------------------------------------------------------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------- |
| R-01 | Complexity of developing a complete open parametric representation         | Very high    | Restricted initial feature vocabulary, reuse existing kernels and progressive conformance profiles            |
| R-02 | Semantic merging of complex engineering changes                            | Very high    | Object-level transactions, dependency analysis, common-ancestor comparison and controlled conflict resolution |
| R-03 | Inconsistent geometry regeneration between applications                    | High         | Documented operation semantics, tolerances and conformance datasets                                           |
| R-04 | Unstable references following geometric modifications                      | High         | Persistent feature identities and explicit topology-reference management                                      |
| R-05 | Incomplete identification of engineering dependencies                      | Very high    | Explicit dependency modelling, validation tests and mandatory professional review where uncertainty remains   |
| R-06 | Excessive initial development scope                                        | Very high    | Restricted vertical demonstrator and phase-based technical acceptance                                         |
| R-07 | Inadequate practical benefit compared with existing software               | High         | Comparative productivity benchmarking and independent field pilots                                            |
| R-08 | Limited access to existing government systems                              | High         | Integration-independent operation, documented adapters and structured exchange                                |
| R-09 | Differences between departmental procedures                                | High         | Versioned domain configurations and configurable authority structures                                         |
| R-10 | Incomplete or inaccurate automated code verification                       | Very high    | Explicit rule scope, independent validation and professional approval                                         |
| R-11 | Incompatible external engineering applications                             | High         | Partial-update mechanisms, exchange reports and incremental conformance support                               |
| R-12 | Insufficient source-code maintenance                                       | High         | Open governance, distributed maintainership and sustainable funding                                           |
| R-13 | New dependency on the BOAS-WS implementation itself                        | High         | Independently implementable specification and competing reference clients                                     |
| R-14 | Insufficient cybersecurity                                                 | Very high    | Security-by-design, independent testing and controlled production deployment                                  |
| R-15 | Institutional resistance                                                   | High         | Voluntary adoption, progressive implementation and demonstrated benefits                                      |
| R-16 | Inappropriate reliance on automated safety assessments                     | Very high    | Distinct validation states, recorded limitations and explicit professional responsibility                     |
| R-17 | Intellectual property restrictions concerning standards and rate libraries | Medium–high  | Licensing assessment and collaboration with relevant organisations                                            |
| R-18 | Inadequate engineering and software collaboration                          | High         | Multidisciplinary development teams and shared technical governance                                           |

# **PART XVI — SCOPE BOUNDARIES**

## **56. Explicit exclusions and non-objectives**

BOAS-WS shall not be developed primarily to:

- Reproduce the graphical interface or workflows of Autodesk Revit.
- Replace one proprietary ecosystem with another closed ecosystem.
- Force professionals to adopt unfamiliar terminology without engineering justification.
- Require separate authoritative discipline models.
- Make periodic model federation the primary coordination mechanism.
- Mandate appointment of BIM coordinators.
- Make every project participant use the same authoring application.
- Depend on continuous internet connectivity for all engineering and field operations.
- Automatically certify construction quantities without professional verification.
- Replace the engineering judgement of qualified professionals.
- Claim comprehensive structural safety solely through automated geometric checks.
- Duplicate existing government financial infrastructure unnecessarily.
- Require government mandates to establish a user base.
- Wait indefinitely for international standards development before undertaking useful innovation.

These exclusions shall not prevent support for conventional BIM exchange, specialist coordination roles or external commercial applications where users find them beneficial.

## **57. Matters requiring further technical specification**

This SRS establishes the intended capabilities and foundational requirements. The following shall be addressed through associated technical specifications and research.

| Technical specification                    | Required outcome                                             |
| ------------------------------------------ | ------------------------------------------------------------ |
| OEIS schema specification                  | Formal definitions of engineering entities and relationships |
| Parametric operation specification         | Portable modelling operations and evaluation semantics       |
| Constraint specification                   | Representation and solution of supported constraints         |
| Dependency specification                   | Change propagation and invalidation rules                    |
| Semantic transaction specification         | Commit, difference, conflict and merge algorithms            |
| Geometry identity specification            | Persistent references to generated geometry                  |
| Analytical information specification       | Portable engineering analysis information                    |
| API specification                          | Independently implementable application interfaces           |
| Security architecture                      | Threat model and security control definitions                |
| Domain configuration specification         | Departmental terminology, rules and workflows                |
| Interoperability conformance specification | Testable levels of application compatibility                 |
| Deployment architecture                    | Hardware, network, storage and recovery arrangements         |
| Validation specification                   | Reference datasets and acceptance procedures                 |

These are necessary technical deliverables, not reasons to abandon the foundational architectural objectives.

# **PART XVII — GLOSSARY**

## **58. Definitions and abbreviations**

| Term                | Definition                                                                                      |
| ------------------- | ----------------------------------------------------------------------------------------------- |
| Asset               | A physical constructed facility, infrastructure system or identifiable component thereof        |
| Authoritative model | The recognised engineering information state for an asset                                       |
| Baseline            | An identifiable accepted model state                                                            |
| BIM                 | Building Information Modelling                                                                  |
| Open BIM            | BIM processes based on open information standards and interoperable technologies                |
| OEIS                | Open Engineering Information Specification; provisional project terminology                     |
| Parametric model    | A model preserving editable parameters, constraints, operations and dependencies                |
| Engineering intent  | Information describing the relationships and decisions underlying an engineering representation |
| Semantic merge      | Integration of engineering changes according to their meaning and dependencies                  |
| Representation      | A purpose-specific view or abstraction of associated asset information                          |
| Commit              | A persistently recorded engineering changeset                                                   |
| GFC                 | Good for Construction                                                                           |
| IFC                 | Industry Foundation Classes                                                                     |
| BCF                 | BIM Collaboration Format                                                                        |
| IDS                 | Information Delivery Specification                                                              |
| MB                  | Measurement Book                                                                                |
| p-MB                | Paper Measurement Book                                                                          |
| BBS                 | Bar Bending Schedule                                                                            |
| BOQ                 | Bill of Quantities                                                                              |
| DSR                 | Delhi Schedule of Rates                                                                         |
| SSR                 | State Schedule of Rates                                                                         |
| RA Bill             | Running Account Bill                                                                            |
| SOB                 | Site Order Book                                                                                 |
| EI                  | Extra Item                                                                                      |
| SI                  | Substituted Item                                                                                |
| JE                  | Junior Engineer                                                                                 |
| AE                  | Assistant Engineer                                                                              |
| EE                  | Executive Engineer                                                                              |
| SE                  | Superintending Engineer                                                                         |
| CE                  | Chief Engineer                                                                                  |
| DSC                 | Digital Signature Certificate                                                                   |
| OTP                 | One-Time Password                                                                               |
| PFMS                | Public Financial Management System                                                              |
| CVC                 | Central Vigilance Commission                                                                    |
| CAG                 | Comptroller and Auditor General of India                                                        |
| API                 | Application Programming Interface                                                               |
| WBS                 | Work Breakdown Structure                                                                        |
| SLA                 | Service-Level Agreement                                                                         |
| TCO                 | Total Cost of Ownership                                                                         |

All applicable user-facing terminology shall remain configurable.

# **PART XVIII — REQUIREMENTS TRACEABILITY**

## **59. Foundational principles and implementation requirements**

| Foundational principle                | Principal functional requirements |
| ------------------------------------- | --------------------------------- |
| One authoritative asset model         | FR-01, FR-04                      |
| Multiple professional representations | FR-01, FR-06, FR-07, FR-09        |
| Open engineering specification        | FR-02, FR-27, FR-28               |
| Complete parametric information       | FR-03                             |
| Continuous engineering integration    | FR-04, FR-05                      |
| Professional responsibility           | FR-05, FR-24, FR-25               |
| Reproducible engineering analysis     | FR-07, FR-08                      |
| Construction information integration  | FR-10, FR-11                      |
| Quantity integrity                    | FR-12, FR-13, FR-15               |
| Indian departmental practices         | FR-14–FR-21                       |
| Field information                     | FR-22, FR-23                      |
| Auditable contractual administration  | FR-15–FR-21, FR-26                |
| External system integration           | FR-27–FR-29                       |
| Lifecycle information                 | FR-30, FR-31                      |
| Product accessibility                 | NFR-01, NFR-02                    |
| Information security and integrity    | NFR-03, NFR-04                    |
| Data sovereignty                      | NFR-05                            |
| Technology sustainability             | NFR-06, Sections 52–54            |
| Voluntary adoption                    | Section 51                        |

## **60. Summary of functional requirements**

| ID    | Functional module                                     |
| ----- | ----------------------------------------------------- |
| FR-01 | Single authoritative asset model                      |
| FR-02 | Open engineering information specification            |
| FR-03 | Open parametric modelling architecture                |
| FR-04 | Semantic version control and engineering transactions |
| FR-05 | Continuous multidisciplinary coordination             |
| FR-06 | Engineering authoring applications                    |
| FR-07 | Engineering analysis and reproducible design          |
| FR-08 | Engineering standards and automated verification      |
| FR-09 | Drawings, schedules and documentation                 |
| FR-10 | Construction activity model                           |
| FR-11 | Construction planning and progress management         |
| FR-12 | Quantity information architecture                     |
| FR-13 | Schedule of Rates and BOQ management                  |
| FR-14 | Configurable statutory and departmental framework     |
| FR-15 | Measurement Book                                      |
| FR-16 | Running Account and Final Bills                       |
| FR-17 | Deviation statements and contractual changes          |
| FR-18 | Bar Bending Schedule                                  |
| FR-19 | Site Order Book and Technical Queries                 |
| FR-20 | Drawing and GFC Register                              |
| FR-21 | Sample, approved make and quality management          |
| FR-22 | Field information capture                             |
| FR-23 | Mobile and offline operation                          |
| FR-24 | Roles and delegated authority                         |
| FR-25 | Professional approvals and authentication             |
| FR-26 | Auditability and accountability                       |
| FR-27 | Open interoperability framework                       |
| FR-28 | Application Programming Interfaces                    |
| FR-29 | Integration with Indian government platforms          |
| FR-30 | As-built information and handover                     |
| FR-31 | Operation, maintenance and digital twins              |

# **PART XIX — STRATEGIC POSITIONING**

## **61. Comparison with prevailing BIM architecture**

The following comparison describes broad architectural tendencies. Individual commercial products and implementations may support capabilities beyond those indicated.

| Aspect                         | Prevailing federated BIM approach          | Proposed BOAS-WS approach                      |
| ------------------------------ | ------------------------------------------ | ---------------------------------------------- |
| Primary information unit       | Discipline or application model            | Physical asset                                 |
| Coordination                   | Federation and reconciliation              | Continuous engineering integration             |
| Common engineering information | May exist in multiple models               | Maintained once where semantically appropriate |
| Parametric information         | Frequently application-dependent           | Open and independently implementable           |
| Model modification             | Application-specific transactions          | Open semantic engineering transactions         |
| Conflict resolution            | Often through coordination workflows       | Routed directly to responsible professionals   |
| BIM coordinator                | Frequently appointed                       | Optional, based on organisational needs        |
| Engineering assumptions        | May reside separately in analysis software | Explicit engineering decisions                 |
| Analytical representations     | Frequently separate application models     | Linked representations of the same asset       |
| Drawings                       | Model-derived within applications          | Derived from authoritative asset information   |
| Construction activities        | Frequently linked through separate systems | First-class information objects                |
| Quantities                     | Primarily model-derived quantities         | Five distinct quantity categories              |
| Indian contractual procedures  | Often require localisation                 | Native configurable domain modules             |
| Data portability               | Dependent on supported exchanges           | Architectural requirement                      |
| Adoption strategy              | Often software or deliverable driven       | Demonstrable professional benefit              |
| Institutional objective        | Effective use of BIM technology            | Development and ownership of core technology   |

BOAS-WS shall incorporate useful lessons from existing BIM implementations while remaining free to adopt fundamentally different solutions.

## **62. Anticipated outcomes**

Successful implementation of BOAS-WS is expected to establish the foundations for:

### **Engineering outcomes**

- Consistent and authoritative engineering information.
- Reduced unnecessary duplication.
- Continuous multidisciplinary coordination.
- Reproducible engineering assessments.
- Traceable design decisions.
- Improved documentation consistency.
- Open parametric information exchange.

### **Construction outcomes**

- Better integration between design and execution.
- Reduced manual quantity transcription.
- Improved measurement traceability.
- More efficient contractual administration.
- Better identification of engineering changes affecting construction.
- Improved quality and progress information.

### **Economic outcomes**

- Reduced dependence on proprietary software subscriptions where viable alternatives exist.
- Lower avoidable product-specific training expenditure.
- Reduced information reconstruction and manual reconciliation.
- Opportunities for competitive Indian engineering software development.

### **National technological outcomes**

- Indigenous engineering information technology.
- Open engineering specifications.
- Independent academic research and development.
- Long-term ownership of infrastructure information.
- Participation of multiple domestic and international software developers.
- Reduced dependence on individual commercial ecosystems.

These outcomes constitute objectives to be established through implementation and independent evaluation, rather than benefits presumed to have already been achieved.

## **63. Declaration of fundamental intent**

> BOAS-WS shall not merely digitise existing construction procedures, reproduce existing BIM software or replace one vendor with another.
>
> It shall reconsider the engineering information architecture upon which construction technology is developed.
>
> A constructed asset is a single engineering reality. Its digital representation shall preserve this unity while supporting the different professional, analytical, construction, contractual and operational perspectives required throughout its lifecycle.
>
> Technology shall assist professionals in creating, verifying, communicating and integrating engineering information without imposing unnecessary duplication, artificial organisational roles or dependence on proprietary representations.
>
> Indian engineering practices shall constitute a legitimate foundation for technological innovation, rather than practices that must necessarily be abandoned to accommodate imported software.
>
> The resulting information architecture shall remain open, independently implementable, professionally accountable and capable of continuous improvement.
>
> The success of BOAS-WS shall ultimately be demonstrated by its usefulness to engineering professionals, construction organisations and asset owners who choose to adopt it because it offers tangible benefits.

**End of Software Requirements Specification — Version 2.0**

# **Appendix A — Recommended initial technical proof of concept**

I would particularly recommend undertaking the following experiment before investing heavily in the wider construction-management modules.

## **A.1 The single-model engineering experiment**

Develop a small open parametric model comprising:

- Four structural grids.
- Two storeys.
- RCC columns and beams.
- A slab.
- Masonry walls.
- Door and window openings.
- A simple services duct.

Allow two independent professionals to work on separate working copies of the same authoritative model.

One professional modifies a structural parameter. The other modifies a related architectural or services requirement.

The system must identify whether the changes are compatible, resolve the supported dependencies and integrate the approved result.

### **Interactive example of proposed merge behaviour**

Proposed beam depth

**450 mm**

Top elevation of services duct

**2750 mm**

Beam soffit elevation

## **2850 mm**

Available clearance

## **100 mm**

Check passed

Professional approval required.

Simulate approval and mergeThis is an illustrative geometry-and-approval simulation, not a working BOAS-WS implementation. The 50 mm clearance is an assumed demonstration rule, not a cited engineering standard. Structural safety and other applicable requirements would require separate verification.

If the project can demonstrate this functionality with open parametric information, persistent object identities, independently maintained working copies and controlled semantic merging, it will have established a genuine technological differentiator.

The measurement, billing and statutory modules can then demonstrate the immediate practical value of that foundation.

# **Appendix B — Important changes from SRS Version 1.0**

The revised specification is intentionally more ambitious in its technological foundation while adopting a more controlled development scope.

| Original SRS                        | Revised SRS                                                                 |
| ----------------------------------- | --------------------------------------------------------------------------- |
| Primarily public works software     | Universal engineering core with Indian public works domain modules          |
| Single unified database             | Single logical authoritative asset model with distributed working copies    |
| Discipline-filtered views           | Multiple linked professional and analytical representations                 |
| Open native schema                  | Independently implementable open engineering specification                  |
| IFC compatibility export            | IFC-compatible exchange with preservation of parametric behaviour           |
| Threshold-based coordination alerts | Native semantic version control and continuous integration                  |
| Automated IS/NBC compliance         | Validated rule-specific checks and reproducible engineering assessments     |
| OTP-based approvals                 | Configurable authentication and legally appropriate electronic signatures   |
| Fixed Indian terminology            | Configurable local terminology and open exchange standards                  |
| Zero-training familiarity           | Minimal product-specific training with appropriate departmental training    |
| Early instrument integration        | Deferred instrument integration without compromising architecture           |
| MB and RA bill focus                | Integrated engineering, construction, contractual and lifecycle information |
| Limited external system integration | Dedicated government and third-party integration architecture               |
| Rapid departmental rollout          | Research, proof of concept, integrated demonstrator and controlled pilots   |
| Open-source application             | Open technological ecosystem supporting independent implementations         |

# **Appendix C — Specification status and unresolved decisions**

Although the fundamental direction is established, several matters remain intentionally open.

- **OEIS** is a provisional name for the proposed engineering information specification.
- The exact parametric serialization, constraint vocabulary and semantic merge algorithms require research and prototyping.
- The proposed open-source technology stack requires technical and licensing evaluation.
- Government API access and independently measured field-level effectiveness of existing departmental systems require further investigation.
- The proposed development timeline, performance benchmarks and productivity targets are indicative, not validated commitments.
- Applicable departmental and legal requirements for authoritative statutory and financial transactions require formal verification before production deployment.
- Detailed software design, formal schemas, interface contracts and module-level test specifications shall follow this SRS.

These unresolved decisions do not undermine the agreed foundational principles. They identify where actual technological research is necessary.

## **Concluding recommendation**

I would consider three outputs to be equally important:

**Open specification**

An independently implementable engineering information standard.

**Core technology**

Parametric modelling, dependencies, semantic merging and continuous coordination.

**Practical applications**

Engineering, construction, measurement and Indian statutory workflows.

The first output protects technological independence. The second establishes genuine innovation. The third establishes relevance and economic demand.

If only the third is developed, BOAS-WS may become another construction-management application.

If only the first two are developed, it may remain an academically interesting research project without widespread adoption.

**The distinctive opportunity lies in developing all three together, beginning with a restricted but complete engineering-to-construction workflow.**

That is the central direction incorporated into SRS Version 2.0.
