# Structural Engineering Ontology: Core Classes (v0.1)

Scope: beams, columns, connections, and the analysis model with its characteristics. Braces and truss members are included because they share the same member model. Surface elements (slabs, walls) are reserved for a later version.

## 1. Conventions

- Prefix `struct:`. Classes are PascalCase, properties are camelCase.
- SI units by default: m, m², m⁴, N, N·m, N·m/rad, Pa. Keep units consistent within one analysis model.
- A physical element is not the same thing as its analysis representation. Every class has a physical side and an analysis side, linked by `representedBy` and `idealizedAs`.
- Material, section, and rigidity class are separate classes or properties, not subclasses. This lets one `Beam` class cover steel, concrete, and timber.
- Connections are classified two ways: by location (beam-to-column, column splice, and so on) and by fastening method (bolted, welded). A connection can belong to one of each.

## 2. Class Hierarchy

```
StructuralThing
├── PhysicalElement
│   ├── LinearMember
│   │   ├── Beam            (PrimaryBeam / girder, SecondaryBeam / joist as role values)
│   │   ├── Column
│   │   ├── Brace
│   │   └── TrussMember     (Chord, Web as role values)
│   └── SurfaceElement      [reserved]
├── StructuralConnection
│   ├── BeamToColumnConnection
│   │   ├── ShearTabConnection
│   │   ├── EndPlateConnection
│   │   └── FlangeAngleConnection
│   ├── BeamToBeamConnection
│   ├── ColumnSpliceConnection
│   ├── ColumnBaseConnection
│   ├── BraceConnection     (gusset-type)
│   ├── BoltedConnection    (fastening method)
│   └── WeldedConnection    (fastening method)
├── ConnectionComponent
│   ├── BoltGroup
│   ├── Bolt
│   ├── WeldGroup / Weld
│   ├── ConnectionPlate
│   ├── Stiffener
│   ├── Angle
│   └── AnchorRod
├── CrossSection
│   ├── IShapeSection
│   ├── HollowSection
│   ├── ChannelSection
│   ├── RectangularSection
│   ├── CircularSection
│   └── ConcreteSection
├── Material
│   ├── SteelMaterial
│   ├── ConcreteMaterial
│   └── TimberMaterial
├── DesignCode              (e.g., EN 1993-1-1, AISC 360, ACI 318)
└── AnalysisModel
    ├── AnalysisNode
    ├── AnalysisElement
    │   ├── FrameElement    (beam-column, 6 DOF per node)
    │   ├── TrussElement    (axial only)
    │   └── SpringElement   (translational or rotational stiffness)
    ├── AnalysisSupport
    ├── AnalysisRelease     (DOF released at an element end)
    ├── RigidOffset
    └── AnalysisCase
        ├── LoadCase
        └── LoadCombination
```

## 3. Physical Classes

| Class | Definition | Key properties |
|---|---|---|
| `Beam` | Linear member that resists transverse load mainly by bending and shear. | `hasStartNode` (1), `hasEndNode` (1), `hasSection` (1), `hasMaterial` (1), `length` (m, derived), `betaAngle` (deg, rotation of local axes), `structuralRole` (Primary, Secondary, Spandrel, Cantilever), `unbracedLengthTop` (m), `unbracedLengthBottom` (m), `lateralRestraintSpacing` (m), `designRatio` (–) |
| `Column` | Linear member that resists axial compression, usually with bending. | `hasStartNode` (1), `hasEndNode` (1), `hasSection` (1), `hasMaterial` (1), `startConnection` (0..1, connection at the bottom end), `endConnection` (0..1, connection at the top end), `storeyHeight` (m), `effectiveLengthFactorMajor` (K_y), `effectiveLengthFactorMinor` (K_z), `unbracedLengthMajor` (m), `unbracedLengthMinor` (m), `swayCondition` (Braced, Unbraced), `isSpliced` (bool), `inclination` (deg), `designRatio` (–) |
| `Brace` | Linear member that resists mainly axial force. | `endCondition` (Pinned, Fixed), `slendernessRatio` (–), `isTensionOnly` (bool), `hasSection`, `hasMaterial` |
| `TrussMember` | Member that carries axial force only. | `memberRole` (Chord, Web, Diagonal, Vertical), `hasSection`, `hasMaterial`, `isIdealizedPinned` (bool, default true) |
| `StructuralConnection` | Physical assembly that transfers force and moment between members. | `connects` (2 or more members), `connectionType` (enum), `rigidityClass` (Pinned, SemiRigid, Rigid), `momentCapacity` Mj,Rd (N·m), `shearCapacity` Vj,Rd (N), `initialStiffness` Sj,ini (N·m/rad), `rotationCapacity` φCd (rad), `eccentricity` (m), `governingLimitState` (enum), `designCode` |
| `BoltedConnection` | Connection whose members are fastened with bolts. Fastening-method class; combines with any location class. | `hasBoltGroup` (1..n), `isSlipResistant` (bool, preloaded friction type), `slipFactor` μ (–) |
| `WeldedConnection` | Connection whose members are joined by welds. Fastening-method class; combines with any location class. | `hasWeldGroup` (1..n), `totalWeldLength` (m, derived), `isFullStrength` (bool) |
| `BoltGroup` | Bolts acting as one fastening unit. | `boltGrade`, `boltDiameter` (mm), `numberOfBolts`, `pattern` (enum), `isPreloaded` (bool), `shearPlanes` (int) |
| `Bolt` | Single fastener and its individual capacities. | `boltGrade`, `boltDiameter` (mm), `shearCapacity` Fv,Rd (N, per shear plane), `tensionCapacity` Ft,Rd (N), `bearingCapacity` Fb,Rd (N) |
| `WeldGroup` | Welds acting as one unit. | `weldType` (Fillet, Butt), `throatSize` (mm), `totalLength` (m), `weldProcess` |
| `CrossSection` | Geometric and section-property record. | `area` (m²), `Iy`, `Iz` (m⁴), `J` (m⁴), `Wel_y`, `Wpl_y` (m³), `shearAreaY` (m²), `depth` (m), `width` (m), `profileName` |
| `Material` | Material constitutive and strength data. | `E` (Pa), `G` (Pa), `fy` (Pa), `fu` (Pa), `density` (kg/m³), `poissonRatio`, `thermalExpansion` (1/K), `grade` |

## 4. Analysis Model Classes

| Class | Definition | Key properties |
|---|---|---|
| `AnalysisModel` | Idealized mechanical representation of the structure used for analysis. | `analysisType` (LinearStatic, FirstOrder, SecondOrderPDelta, Buckling, Modal, NonlinearMaterial), `dimension` (2D, 3D), `unitSystem`, `coordinateSystem`, `sourceSoftware`, `version` |
| `AnalysisNode` | Point where analysis elements meet or where supports are applied. | `x`, `y`, `z` (m), `dofRestraint` (6 booleans), `hasSupport` (0..1), `mapsToConnection` (0..1), `representsJoint` (0..1) |
| `FrameElement` | Beam-column element with 6 DOF per node. | `hasStartNode`, `hasEndNode`, `hasSection`, `hasMaterial`, `localAxisRotation` (deg), `releaseStart` (6 booleans), `releaseEnd` (6 booleans), `offsetStart`, `offsetEnd` (vectors, m), `stiffnessModifier` (e.g., cracked-section EI factor), `representedBy` (1..n) |
| `TrussElement` | Axial-only element. | Same as `FrameElement`, with axial DOF only |
| `SpringElement` | Element that carries stiffness between two nodes or between a node and ground. | `kTranslational` (N/m), `kRotational` (N·m/rad), `direction`, `idealizes` (`StructuralConnection`) |
| `AnalysisSupport` | Boundary condition at a node. | `supportType` (Fixed, Pinned, Roller, Spring, Free), `restraint` (6 booleans), `springStiffness`, `prescribedSettlement` (m) |
| `AnalysisRelease` | Release of one or more DOFs at an element end. | `releasedDOF` (enum list), `appliedAt` (start or end) |
| `RigidOffset` | Rigid link for eccentricity between a node and a member end. | `offsetVector` (m), `appliedAt` |

## 5. Object Properties (Relationships)

| Property | Domain → Range | Cardinality | Meaning |
|---|---|---|---|
| `representedBy` | PhysicalElement → AnalysisElement | 1..n | A physical member is idealized by one or more analysis elements (more than one if the member is split). |
| `idealizedAs` | StructuralConnection → AnalysisRelease ∪ SpringElement ∪ RigidOffset | 1..n | The analysis form of a connection. |
| `connects` | StructuralConnection → PhysicalElement | 2..n | Members joined by the connection. |
| `hasComponent` | StructuralConnection → ConnectionComponent | 0..n | Bolts, welds, plates, and other parts. |
| `hasBoltGroup` | BoltedConnection → BoltGroup | 1..n | Bolt groups that make up the connection. |
| `hasWeldGroup` | WeldedConnection → WeldGroup | 1..n | Weld groups that make up the connection. |
| `startConnection` | Column → StructuralConnection | 0..1 | Connection at the column's start end. |
| `endConnection` | Column → StructuralConnection | 0..1 | Connection at the column's end end. |
| `hasStartNode` / `hasEndNode` | LinearMember or FrameElement → AnalysisNode | 1 each | Member ends. |
| `hasSection` | LinearMember or FrameElement → CrossSection | 1 | Section assignment. |
| `hasMaterial` | LinearMember or FrameElement → Material | 1 | Material assignment. |
| `hasSupport` | AnalysisNode → AnalysisSupport | 0..1 | Support at a node. |
| `belongsTo` | AnalysisNode, AnalysisElement → AnalysisModel | 1 | Model membership. |
| `checkedAgainst` | PhysicalElement, StructuralConnection → DesignCode | 0..n | Governing design standard. |

## 6. Characteristics Recorded for Each Concept

**Member characteristics (beam, column, brace, truss):** geometry (length, orientation, `betaAngle`), section and material, end connectivity, lateral bracing and unbraced lengths, effective length factors, sway classification, design utilization.

**Connection characteristics:** rigidity class, moment and shear capacity, rotational stiffness, rotation capacity, eccentricity, fastening method (bolted or welded) and its groups, governing limit state, design code.

**Analysis characteristics:** analysis type, dimension, unit system, node coordinates and restraints, element releases and offsets, stiffness modifiers, spring stiffnesses, load cases and combinations.

## 7. Constraints (Axioms)

| ID | Constraint |
|---|---|
| C1 | Each `Beam` and `Column` is represented by analysis elements whose start and end nodes match its `hasStartNode` and `hasEndNode`. |
| C2 | Start and end nodes of any member are distinct, and `length` > 0. |
| C3 | A `Column` has `inclination` within a configurable tolerance of vertical (default 5°, a project parameter). |
| C4 | `rigidityClass = Pinned` implies either a moment `AnalysisRelease` about the connection's bending axis, or `initialStiffness` ≤ the pinned limit. |
| C5 | `rigidityClass = Rigid` implies no moment release at the connected ends, and `initialStiffness` ≥ the rigid limit. |
| C6 | `rigidityClass = SemiRigid` implies the connection is idealized by a `SpringElement` with `kRotational` equal to `initialStiffness`. |
| C7 | Every analysis element that represents a `Beam` or `Column` has a `hasSection` and a `hasMaterial`. |
| C8 | Mapping from physical members to analysis elements is total: every `LinearMember` in design scope has at least one `representedBy` link. |
| C9 | All quantities within one `AnalysisModel` share one unit system. |
| C10 | `dofRestraint` has 3 DOF per node for 2D models and 6 DOF per node for 3D models. |
| C11 | If a `Column` has a `startConnection` or `endConnection`, that `StructuralConnection` lists the column in its `connects`, and it is the connection mapped to the matching end node (`hasStartNode` for `startConnection`, `hasEndNode` for `endConnection`) via `mapsToConnection`. |
| C12 | A `BoltedConnection` has at least one `hasBoltGroup`. If `isSlipResistant` = true, each of its `BoltGroup`s has `isPreloaded` = true. |
| C13 | A `WeldedConnection` has at least one `hasWeldGroup`, and `totalWeldLength` equals the sum of `totalLength` over its `hasWeldGroup`. |

**Note on C4–C6:** the rigid and pinned limits come from the design code and depend on the frame type. EN 1993-1-8 §5.2.2.5, for example, uses `kb` = 8 for braced frames and 25 for unbraced frames when setting the rigid limit, and a 0.5 factor for the pinned limit. Verify against the edition in use before encoding these as rules, and store the limits in `DesignCode` rather than in the constraints.

## 8. Alignment with IFC 4 (Draft, Verify Against Schema)

| Ontology class | IFC 4 entity (candidate) |
|---|---|
| `Beam` (physical) | `IfcBeam` |
| `Column` (physical) | `IfcColumn` |
| `Brace` (physical) | `IfcMember`, PredefinedType `BRACE` |
| `AnalysisModel` | `IfcStructuralAnalysisModel` |
| `FrameElement` / `TrussElement` | `IfcStructuralCurveMember` |
| `AnalysisNode` | `IfcStructuralPointConnection` |
| `AnalysisSupport` | `IfcBoundaryNodeCondition` |
| `AnalysisRelease` | `IfcBoundaryEdgeCondition` (on a curve connection) |
| `SpringElement` (nodal) | `IfcBoundaryNodeCondition` with stiffness values |
| `StructuralConnection` (analysis) | `IfcStructuralCurveConnection` |
| `BoltGroup` / `WeldGroup` | `IfcMechanicalFastener` / `IfcFastener` (bolts); weld modeling varies |
| `CrossSection` | `IfcSectionProperties` / `IfcProfileDef` |
| `Material` | `IfcMaterial` / `IfcMechanicalMaterialProperties` |

## 9. Open Decisions for the Team

1. Which design code (EN, AISC, ACI) sets the rigidity limits? This determines the threshold values in C4–C6.
2. Should `SurfaceElement` (slabs, walls, diaphragms) be included in v0.2?
3. Is IFC the primary exchange format, or is CIS/2 or a software-specific model the main source?
4. Should `structuralRole` remain a value list, or should `PrimaryBeam` and `SecondaryBeam` become subclasses for reasoning?
5. How are split members (one physical beam, several analysis elements) recorded, and which value owns the design utilization?

## 10. Version

v0.1: draft class and property set, not yet validated against a real model or the IFC schema. Next steps: encode in OWL/Turtle, validate with SHACL shapes, and test against one steel frame and one concrete frame.
