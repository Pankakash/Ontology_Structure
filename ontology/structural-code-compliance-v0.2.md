# Structural Engineering Ontology: Building Code Compliance (v0.2 companion draft)

Scope: how a design is shown to meet the building code that applies to it. It adds the classes for jurisdictions, code editions, individual code provisions, the building they apply to, and the compliance records and waivers that link a provision to evidence. It extends v0.1 (physical and analysis classes) and the v0.2 workflow doc. It does not change them.

## 1. Conventions

- Prefix `struct:`. PascalCase classes, camelCase properties, SI units, as in v0.1.
- Code text is not stored in the ontology. A `CodeProvision` stores a reference, a parameter value, and an applicability rule. Copyrighted wording stays in the source standard.
- Compliance is a claim with evidence. A `ComplianceRecord` asserts that something meets a provision, and the assertion is only as good as the linked evidence.
- Compliance and design are separate. A check (`DesignCheck`) computes a result. A compliance record decides whether that result satisfies a provision.

## 2. Class Hierarchy (additions)

```
StructuralThing (v0.1)
├── DesignProcess (v0.2)
│   └── DesignCheck
│       └── ULSCheck / SLSCheck     (extended: governingProvision)
├── ComplianceFramework
│   ├── Jurisdiction
│   ├── CodeEdition                 (edition of a DesignCode in force)
│   ├── CodeProvision               (one clause or parameter in an edition)
│   └── ComplianceWaiver            (approved deviation)
├── Building
└── ComplianceRecord                (claim that a subject meets a provision)
```

DesignCode (v0.1) gains properties in §3. It stays the root of the code hierarchy.

## 3. Classes and Key Properties

| Class | Definition | Key properties |
|---|---|---|
| `Jurisdiction` | Legal authority that adopts and enforces codes. | `name`, `country`, `adoptsCode` (DesignCode, 1..n), `authorityHavingJurisdiction` (text) |
| `DesignCode` (v0.1, extended) | A design standard. | `standardNumber` (e.g., EN 1993-1-1, AISC 360, ACI 318), `family` (Eurocode, AISC, ACI, other), `edition`, `adoptedBy` (Jurisdiction, 0..n), `supersedes` (DesignCode, 0..1) |
| `CodeEdition` | A specific edition or amendment of a code, adopted for a jurisdiction and date range. | `ofCode` (DesignCode, 1), `editionLabel`, `amendment` (text), `effectiveFrom`, `effectiveTo` (dates), `appliesIn` (Jurisdiction, 1..n) |
| `CodeProvision` | One clause or parameter in a code edition that a design must meet. | `clauseReference` (e.g., EN 1993-1-8 §5.2.2.5), `provisionType` (Requirement, Parameter, Method, Exemption), `normativeStatus` (Mandatory, Recommended, Informative, Alternative), `parameterName`, `parameterValue`, `unit`, `partOf` (CodeEdition, 1), `applicability` (text rule, see C2), `supersedes` (CodeProvision, 0..1) |
| `Building` | The structure and the classification that determines which provisions apply. | `name`, `jurisdiction` (Jurisdiction, 1), `occupancyClass`, `riskCategory`, `heightM` (m), `storeyCount`, `seismicDesignCategory`, `designWorkingLife` (years), `classifiedBy` (Agent), `hasCodeEdition` (CodeEdition, 1..n) |
| `ComplianceRecord` | Claim that one subject meets one provision, with status and evidence. | `status` (Compliant, NonCompliant, NotAssessed, Waived, Alternative), `method` (Calculation, Test, Prescriptive, PerformanceBased, Alternative), `subject` (StructuralThing or Deliverable, 1), `meets` (CodeProvision, 1), `evidence` (DesignCheck, AnalysisResult, ModelExport, Document, 0..n), `assessedBy` (Agent), `assessmentDate`, `waiver` (ComplianceWaiver, 0..1) |
| `ComplianceWaiver` | Approved deviation from a mandatory provision, with conditions. | `reason` (text), `conditions` (text), `approvedBy` (Agent, role Approver), `approvalDate`, `validUntil` (date), `alternativeEvidence` (text) |

Extension to v0.2 `DesignCheck` (ULSCheck and SLSCheck):

| Property | Domain → Range | Cardinality | Meaning |
|---|---|---|---|
| `governingProvision` | DesignCheck → CodeProvision | 0..1 | Provision the check implements. Replaces the free-text `governingClause` in v0.2. |

## 4. Object Properties

| Property | Domain → Range | Cardinality | Meaning |
|---|---|---|---|
| `adoptsCode` | Jurisdiction → DesignCode | 1..n | Codes in force in the jurisdiction. |
| `hasCodeEdition` | Building → CodeEdition | 1..n | Editions the building is designed to. |
| `partOf` | CodeProvision → CodeEdition | 1 | Which edition the clause belongs to. |
| `meets` | ComplianceRecord → CodeProvision | 1 | Provision being assessed. |
| `subjectOf` | StructuralThing, Deliverable → ComplianceRecord | 0..n | Records about a member, connection, or deliverable. |
| `evidencedBy` | ComplianceRecord → DesignCheck, AnalysisResult, ModelExport, Document | 0..n | Evidence for the claim. |
| `waivedBy` | ComplianceRecord → ComplianceWaiver | 0..1 | Waiver for a non-compliant or alternative case. |
| `adoptsProvision` | BasisOfDesign (v0.2) → CodeProvision | 0..n | Provisions the basis of design commits to. |
| `invalidates` | CodeEdition, CodeProvision → ComplianceRecord, DesignCheck | 0..n | An edition change or amended clause makes earlier compliance records stale. |

## 5. Constraints

| ID | Constraint |
|---|---|
| CC1 | A `ComplianceRecord` has exactly one `meets` provision and one `subject`. |
| CC2 | A `CodeProvision` applies to a `Building` only if the Building's `jurisdiction` adopts the provision's `ofCode` and its `occupancyClass`, `riskCategory`, and `heightM` satisfy the `applicability` rule. |
| CC3 | `status = Compliant` requires at least one `evidencedBy` link to a `DesignCheck` with `result = Pass`, or to a documented `Prescriptive` method. A `ComplianceRecord` with no evidence is `NotAssessed`. |
| CC4 | Every `CodeProvision` with `normativeStatus = Mandatory` that applies to the building has a `ComplianceRecord`. |
| CC5 | `status = Waived` requires a `waivedBy` `ComplianceWaiver` with `approvedBy` role Approver, non-empty `conditions`, and a `validUntil` date. |
| CC6 | A `DesignCheck` with `governingProvision` set uses that provision's `parameterValue` as its `limitValue`, unless a `ComplianceWaiver` covers the check. |
| CC7 | All `CodeProvision` records a `BasisOfDesign` adopts belong to a `CodeEdition` that the `Building` `hasCodeEdition` links to. Mixed editions of one code need a recorded `DesignDecision`. |
| CC8 | `status = NonCompliant` cannot appear in an `Issue` of type ForConstruction or AsBuilt. It must be resolved or waived first. |
| CC9 | Before design freeze (v0.2 gate G9), every applicable `Mandatory` provision has a `ComplianceRecord` with status Compliant or Waived. |
| CC10 | When a `CodeEdition` is superseded, its `ComplianceRecord`s become `NotAssessed` until reassessed against the new edition. Their `evidencedBy` links are kept for audit. |

## 6. Workflow Integration (v0.2 stages)

| Stage (v0.2) | Compliance activity | Records |
|---|---|---|
| 1 Brief | Record the jurisdiction and the building's classification (occupancy, risk category, height, seismic category). | `Building`, `Jurisdiction` |
| 2 Basis of design | Select the code editions and the provisions the design commits to. Confirm CC2 and CC7. | `CodeEdition`, `CodeProvision`, `BasisOfDesign.adoptsProvision` |
| 4 Actions | Link load and partial-factor provisions to `Action` and `LoadCombination` records (`sourceCode`). | `Action`, `LoadCombination` |
| 7 Member checks | Each `ULSCheck` and `SLSCheck` gets a `governingProvision`. Limits come from the provision (CC6). | `ComplianceRecord` per member and check family |
| 8 Connection design | Connection checks link to connection provisions. Rigidity limits come from the code (v0.1 C4–C6). | `ComplianceRecord` per connection |
| 9 Freeze | Run CC4 and CC9. Any gap blocks the gate. | `ComplianceRecord` set, freeze `DesignDecision` |
| 12 Issue | Run CC8. Only compliant or waived provisions can be issued for construction. | `Issue` |

## 7. Alignment

- `Jurisdiction` and `CodeEdition` have no direct IFC entity. A candidate mapping is `IfcLibraryReference` or `IfcClassificationReference` for provisions, and `IfcDocumentReference` for the edition text. Verify against the IFC 4 schema before use.
- `ComplianceRecord` has no direct IFC equivalent. Store it as a property set or in a separate compliance register that refers to model element IDs.

## 8. Open Decisions for the Team

1. Should `Building` be a top-level class with one `Jurisdiction`, or should several buildings in one project each carry their own?
2. Should a performance-based design (`method = PerformanceBased`) be a separate class with its own evidence rules, or a `ComplianceRecord` method value?
3. Should `CodeProvision.applicability` be a structured rule (with fields for occupancy, height, and risk category) or stay as text? Structured rules make CC2 checkable.
4. Should `Waived` be allowed for `Mandatory` provisions at all, or should waivers be limited to `Recommended`?
5. Is `seismicDesignCategory` a Building property, or should seismic provisions carry their own classification?

## 9. Version

v0.2 companion draft: compliance classes, constraints CC1–CC10, and links into the v0.2 workflow stages. Not validated against a live project or a specific code edition. Next steps: pick one code edition (for example EN 1993-1-1 and EN 1993-1-8) and encode its provisions as `CodeProvision` instances to test CC2–CC6 on one frame.
