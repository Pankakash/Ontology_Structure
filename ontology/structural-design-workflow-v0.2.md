# Structural Engineering Ontology: Design Workflow (v0.2 draft)

Scope: the process from client brief to issued design drawings. It adds the classes that record each stage, the decisions, checks, and revisions it produces, and the deliverables it issues. It extends v0.1 and does not change any v0.1 class. Physical members, connections, and analysis elements stay in v0.1 and are referenced from here.

## 1. Conventions

- Prefix `struct:`. Classes are PascalCase, properties are camelCase, SI units, as in v0.1.
- Workflow classes are records. They say what was decided, checked, produced, by whom, and when. They do not restate geometry or capacities. Those stay on v0.1 classes and are referenced.
- Stages are ordered by `precedes`. Iteration is modelled by a new record that `revises` or `supersedes` an earlier one, never by a cycle in the stage graph.
- Every review gate is a `DesignDecision` with `isGate = true`.

## 2. The Workflow at a Glance

```
Brief → Basis of Design → Concept → Actions → Analysis Model → Analysis Run
                                                                 │
                       ┌─────────────── Member Design Checks ◄───┤
                       │   (fail → revise section / model)       │
                       └──► Connection Design ──► Design Freeze ─┘
                                                      │
                  Detailing / Model Export ◄──────────┘
                                │
                  Drawings & Schedules ──► Check ──► Issue
```

Iteration loops: Member Design → Analysis Model (section change). Connection Design → Analysis Model (rigidity change, which must stay consistent with v0.1 C4–C6). Drawing check → Drawings (comment cycle).

## 3. Class Hierarchy (additions)

```
StructuralThing (v0.1)
├── DesignProcess
│   ├── DesignBrief
│   ├── BasisOfDesign
│   ├── StructuralConcept          (candidate framing scheme)
│   ├── DesignStage
│   │   ├── ConceptStage
│   │   ├── ActionStage
│   │   ├── AnalysisStage
│   │   ├── MemberDesignStage
│   │   ├── ConnectionDesignStage
│   │   ├── FreezeStage
│   │   ├── DetailingStage
│   │   └── DocumentationStage
│   ├── Requirement
│   ├── DesignDecision
│   ├── DesignCheck
│   │   ├── ULSCheck               (strength, buckling, lateral-torsional buckling, connection)
│   │   └── SLSCheck               (deflection, drift, vibration)
│   ├── Revision
│   └── Issue
├── Action                         (physical load or action; magnitudes live here)
│   ├── PermanentAction            (G)
│   ├── VariableAction             (Q, snow S, wind W)
│   ├── SeismicAction              (E)
│   └── AccidentalAction           (A)
├── AnalysisResult
├── Deliverable
│   ├── DrawingSheet
│   │   ├── GeneralArrangementDrawing
│   │   ├── FramingPlan
│   │   ├── ConnectionDetailDrawing
│   │   └── FabricationDrawing
│   ├── MemberSchedule
│   ├── CalculationNote
│   └── ModelExport                (IFC, CIS/2, native)
└── Agent (not a StructuralThing)
    ├── Organisation
    ├── Person
    └── Role                       (Client, Designer, Checker, Approver, Fabricator, Contractor)
```

Extension of v0.1: `LoadCase` and `LoadCombination` (v0.1 §2, under `AnalysisCase`) gain the properties below.

## 4. Classes and Key Properties

| Class | Definition | Key properties |
|---|---|---|
| `DesignBrief` | Client's statement of need as received. | `clientName`, `purpose`, `occupancyUse`, `designLife` (years), `site`, `riskCategory`, `budgetLimit`, `issuedBy` (Agent), `issueDate`, `hasRequirement` (1..n), `governedBy` (DesignCode, 1..n) |
| `Requirement` | One testable statement the design must meet. | `requirementType` (Functional, Performance, Constraint), `description`, `limitValue`, `unit`, `priority`, `verifiedBy` (DesignCheck, 0..n) |
| `BasisOfDesign` | Agreed rules for the design: codes, methods, load basis, and limits. | `analysisType` (from AnalysisModel), `unitSystem`, `materialBasis`, `loadBasis`, `serviceabilityLimits`, `approvedBy` (Agent) |
| `StructuralConcept` | A candidate framing scheme. | `lateralSystem` (MomentFrame, BracedFrame), `bayWidth` (m), `storeyCount`, `gridSpacingX`, `gridSpacingY` (m), `estimatedSteelMass` (kg) |
| `Action` | A physical load or action with its magnitude and source. | `actionCategory` (Permanent, Variable, Snow, Wind, Seismic, Accidental), `magnitude`, `unit` (N, N/m, or Pa), `direction`, `appliesTo` (PhysicalElement, or surface area while SurfaceElement is reserved), `sourceCode` (DesignCode) |
| `LoadCase` | Group of actions analysed together. | `hasAction` (1..n) |
| `LoadCombination` | Factored combination of load cases. | `limitState` (ULS, SLS, ACC), `combinationFactor` (γ, ψ, per action), `combines` (LoadCase, 1..n) |
| `AnalysisResult` | Output from one analysis run for one load case or combination. | `forCase` (LoadCase or LoadCombination), `maxMoment` (N·m), `maxShear` (N), `maxAxial` (N), `maxDisplacement` (m), `maxDrift` (–), `softwareRun`, `runDate` |
| `DesignStage` | One step of the workflow, with status and ownership. | `stageType`, `status` (NotStarted, InProgress, Complete, Superseded), `ownedBy` (Agent), `precedes` (DesignStage, 0..n), `produces` (Deliverable or analysis or physical records, 0..n) |
| `DesignDecision` | A recorded choice with rationale and a gate outcome. | `decision` (text), `optionsConsidered` (text), `rationale` (text), `decidedBy` (Agent), `decisionDate`, `isGate` (bool), `gateStatus` (Approved, Rejected, Conditional), `supersedes` (DesignDecision, 0..1), `appliesTo` (any workflow or v0.1 record) |
| `DesignCheck` | One verification of a demand against a capacity or limit. | `checkType`, `governingClause` (text, e.g., code clause), `demandValue`, `capacityValue` (or `limitValue`), `unit`, `utilization` (–), `result` (Pass, Fail, Marginal), `verifiedBy` (Agent), `subject` (PhysicalElement or StructuralConnection, 1), `verifies` (Requirement, 0..n) |
| `Revision` | A change to a deliverable or design record, with the reason. | `revisionCode` (e.g., P01, C02), `reason` (ClientChange, CheckComment, Clash, DesignChange), `changeSummary` (text), `revises` (1..n), `supersedes` (Revision, 0..1), `requestedBy`, `date` |
| `Issue` | A formal release of a set of deliverables to a named audience. | `issueStatus` (Draft, ForReview, ForApproval, ForConstruction, AsBuilt), `issueDate`, `issuedTo` (Agent, 1..n), `includes` (Deliverable, 1..n) |
| `DrawingSheet` | Drawing sheet, the human-readable output. | `sheetNumber`, `title`, `scale`, `paperSize`, `drawnBy`, `checkedBy` (Agent), `currentRevision` (Revision), `showsElement` (PhysicalElement or StructuralConnection, 0..n), `derivedFrom` (ModelExport, 1) |
| `MemberSchedule` | Tabular list of members with section, material, and mass. | `rowsFor` (LinearMember, 1..n), `derivedFrom` (ModelExport, 1), `currentRevision` (Revision) |
| `ModelExport` | Snapshot of the model handed to other parties or tools. | `format` (IFC 4, IFC 2x3, CIS/2, native), `exportDate`, `exportedFrom` (AnalysisModel or detailing model), `contentsHash` |
| `Role` | Responsibility an Agent holds on a record. | `roleName` (Designer, Checker, Approver, Client, Fabricator), `scope` (text) |

## 5. Object Properties (Additions)

| Property | Domain → Range | Cardinality | Meaning |
|---|---|---|---|
| `governedBy` | DesignBrief, BasisOfDesign → DesignCode | 1..n | Codes that apply to the work. |
| `hasRequirement` | DesignBrief → Requirement | 1..n | What the brief asks for. |
| `verifiedBy` | Requirement → DesignCheck | 0..n | Checks that confirm a requirement is met. |
| `selects` | DesignDecision → StructuralConcept | 0..1 | The concept chosen at a concept gate. |
| `hasAction` | LoadCase → Action | 1..n | Actions in a load case. |
| `combines` | LoadCombination → LoadCase | 1..n | Load cases in a combination (with factors). |
| `usesModel` | AnalysisStage → AnalysisModel | 1 | Model the stage analyses (v0.1). |
| `producesResult` | AnalysisStage → AnalysisResult | 1..n | Results from the run. |
| `hasCheck` | PhysicalElement, StructuralConnection → DesignCheck | 0..n | Checks on a member or connection. |
| `precedes` | DesignStage → DesignStage | 0..n | Ordering between stages. |
| `invalidates` | DesignDecision, Revision → AnalysisStage, DesignCheck | 0..n | A change that makes earlier results stale. |
| `causesRevision` | DesignCheck (Fail) → Revision | 0..1 | Failed check that triggers a change. |
| `includes` | Issue → Deliverable | 1..n | Deliverables in a release. |
| `revises` | Revision → Deliverable or design record | 1..n | What the revision changes. |
| `signedBy` | DesignCheck, DesignDecision, Revision, Issue → Agent | 0..n | Who verified, decided, or released it. Carries a Role. |
| `derivedFrom` | DrawingSheet, MemberSchedule → ModelExport | 1 | Drawings come from a model snapshot, not from separate geometry. |

## 6. Workflow Stages (Brief to Drawings)

| # | Stage | What happens | Records created | Gate exit (G) |
|---|---|---|---|---|
| 1 | Brief and requirements | Client brief is logged and broken into testable requirements. | `DesignBrief`, `Requirement`, `Role` | G1: brief accepted, every requirement has a limit or a test. |
| 2 | Basis of design | Codes, analysis type, units, load basis, and serviceability limits are fixed. | `BasisOfDesign`, `DesignDecision` | G2: approved by lead engineer. Locks `unitSystem` (C9). |
| 3 | Concept | Candidate framing schemes are compared; one is selected. | `StructuralConcept` (several), `DesignDecision` (`selects`) | G3: concept approved by client and engineer. |
| 4 | Actions and load cases | Permanent, variable, snow, wind, and seismic actions are sized and grouped into load cases and combinations by limit state. | `Action`, `LoadCase`, `LoadCombination` | G4: load schedule signed off. |
| 5 | Analysis model | Nodes, frame elements, supports, and releases are built from the concept. Connections are idealized per v0.1 C4–C6. | `AnalysisModel` (v0.1), `FrameElement`, `AnalysisSupport`, `AnalysisRelease` | G5: model passes v0.1 C1, C2, C7, C8, C9, C10, C11. |
| 6 | Analysis run | Model is run for each load case and combination. | `AnalysisStage`, `AnalysisResult` | G6: results converged and reviewed for unexpected reactions. |
| 7 | Member design checks | Each `LinearMember` is checked at ULS (strength, buckling, LTB) and SLS (deflection, drift). `designRatio` is set. | `ULSCheck`, `SLSCheck`, `MemberDesignStage` | G7: every member has `result = Pass`. Failures raise `Revision` and loop back to stage 5. |
| 8 | Connection design | Bolted and welded connections are sized. Moment, shear, and rotational stiffness are derived. Rigidity class is set. | `ConnectionDesignStage`, `ULSCheck` (connection), updated `StructuralConnection` | G8: capacities and rigidity class confirmed. A rigidity change loops back to stage 5. |
| 9 | Design freeze | All requirements are verified and the model is archived. | `FreezeStage`, `DesignDecision` (freeze, isGate), `ModelExport` | G9: every `Requirement` has a passing `verifiedBy` (W2). |
| 10 | Detailing and model export | Detailing model is built, clash-checked, and exported in an open format. | `DetailingStage`, `ModelExport` (IFC, see v0.1 §8) | G10: clash check passed or accepted with `Revision`. |
| 11 | Drawings and schedules | Drawing sheets, member schedules, and connection details are generated from the export. | `DrawingSheet`, `MemberSchedule`, `DocumentationStage` | G11: drawn by one Agent and checked by a different Agent (W8). |
| 12 | Issue | Drawings are released as a package with a revision code. | `Issue`, `Revision` | G12: issue approved. Superseded records are not included (W10). |

## 7. Constraints (Workflow Axioms)

| ID | Constraint |
|---|---|
| W1 | A `DesignBrief` has at least one `Requirement` and at least one `governedBy` DesignCode. |
| W2 | Every `Requirement` in a frozen design has at least one `verifiedBy` DesignCheck with `result = Pass`. |
| W3 | For a ULS check, `utilization = demandValue / capacityValue`, and `result = Pass` iff `utilization ≤ 1.0`. For an SLS check, `result = Pass` iff `demandValue ≤ limitValue`. |
| W4 | A member's `designRatio` (v0.1) equals the maximum `utilization` over its ULS checks. It is derived, not entered by hand. |
| W5 | An `AnalysisStage` feeds `MemberDesignStage` only if its `usesModel` satisfies v0.1 C1–C13. |
| W6 | A ULS check uses a `LoadCombination` with `limitState = ULS`. An SLS check uses `limitState = SLS`. |
| W7 | Re-running a stage creates a new instance that `supersedes` the old one. The `precedes` graph stays acyclic. |
| W8 | The `signedBy` Agent with role Checker on a `DrawingSheet` or `Issue` is not the Agent with role Designer or Drawer on the same record (four-eyes rule). |
| W9 | A `DrawingSheet` or `MemberSchedule` `derivedFrom` a `ModelExport` created after the latest `Revision` of every element it shows. |
| W10 | Superseded records (`DesignDecision`, `Revision`, `DesignStage`) are not included in an active `Issue`. |
| W11 | A `DesignDecision` or `Revision` that changes a section, material, or connection rigidity `invalidates` every `AnalysisStage` and `ULSCheck` that depended on the old value. Those records are marked Superseded. |

## 8. Relationship to v0.1

- A `Beam` or `Column` reached in stage 7 gets its `designRatio` from W4. Its checks are linked with `hasCheck`.
- A `StructuralConnection` reached in stage 8 gets its `rigidityClass`, `momentCapacity`, and `initialStiffness` from the connection design. C4–C6 then apply to its `idealizedAs` records.
- The stage 5 analysis model is the `ModelExport` source for stages 10 and 11. Drawings do not hold their own geometry.
- Stage 4 `Action` records use `sourceCode`, so DesignCode values in `DesignCode` (v0.1) drive load factors and limits.
- Area loads on floors and walls need `SurfaceElement`, which is still reserved. Until then they are applied to frame members as line loads, and this is recorded on the `Action` as `appliesTo` with a note.

## 9. Open Decisions for the Team

1. Should `Action` magnitudes be stored once in a shared library and referenced by load cases, or created per load case?
2. Should `ULSCheck` and `SLSCheck` be subclasses (as shown here) or a `checkType` value list? This matches open decision 4 in v0.1.
3. Should drawings be modelled as data only (sheet metadata plus the `ModelExport` link), with the image left outside the ontology? The current draft assumes yes.
4. Gate criteria (G1–G12) depend on the contract. Should they map onto the project's stage definitions, such as ISO 19650 information stages, or stay generic?
5. Should W2 (every requirement verified before freeze) block freeze, or only warn?

## 10. Version

v0.2 draft: workflow classes, stage table, and constraints W1–W11, added to v0.1 without changing it. Not validated against a live project. Next steps: encode in OWL/Turtle alongside v0.1, write SHACL shapes for W1–W11, and walk one steel frame from brief to drawing sheet to check that every stage produces the records above.
