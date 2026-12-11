# Structural Engineering Ontology: New Zealand Code Profile (v0.2 companion draft)

Scope: instantiates the code, edition, provision, jurisdiction, and building classes (v0.1 and the v0.2 compliance companion) for New Zealand. It answers v0.1 open decision 1 for NZ work. EN and AISC examples in v0.1 stay as examples and are not removed.

Status date: December 2026. Edition status below was checked against public sources on that date. Items marked VERIFY conflict across sources or could not be confirmed, and must be checked against Standards New Zealand or MBIE before they are encoded.

## 1. Regulatory Frame

- Jurisdiction: New Zealand. Authority: MBIE (Ministry of Business, Innovation and Employment) publishes the Building Code acceptable solutions and verification methods. Building consent authorities (BCAs) are the authority having jurisdiction for each project.
- Performance requirement: NZ Building Code clause B1 Structure (loads, stability, and structural performance). Clause B2 Durability also applies to structural steel and is covered by SNZ TS 3404:2018.
- Compliance routes for B1, all optional:
  - Acceptable Solution (AS): prescriptive, mainly houses and small buildings.
  - Verification Method (VM): calculation route for buildings, citing the design standards.
  - Alternative Solution: any other route, supported by evidence.
- A BCA must accept a correctly followed AS or VM as evidence of compliance. Following one is not mandatory, so the mandatory thing is the performance clause, not the standard.

## 2. Code Instances

| Instance (`DesignCode`) | Scope | Status (Dec 2026) | Notes |
|---|---|---|---|
| AS/NZS 1170.0 (General principles) | ULS and SLS limit states, annual probability of exceedance, importance levels, combinations | Current. Joint Australian and NZ standard. | Defines the `importanceLevel` and annual probability inputs used by 1170.1 to 1170.5. |
| AS/NZS 1170.1 (Permanent, imposed and other actions) | Dead, live, and other actions. Basis for `Action` values | Current in NZ. Reconfirmed 2016. | Cited by B1/VM1 and B1/AS1. |
| AS/NZS 1170.2 (Wind actions) | Wind pressure and actions | VERIFY edition. Sources disagree. The NZ citation list shows the 2002 edition with amendment 1, and a Standards Australia listing shows the 2011 edition as superseded by a 2016 reconfirmed version. | Confirm which edition the current B1 Verification Method cites before encoding. |
| AS/NZS 1170.3 (Snow and ice actions) | Snow loads | Current. Listed as part of the 1170 suite in B1 practice advisory 9. | Edition: 2003. |
| NZS 1170.5:2004 (Earthquake actions, New Zealand) | Seismic actions for NZ | Current. Sponsored by Standards New Zealand. | Cited by B1/AS1. The 2004 edition is the one listed as current. |
| NZS 4203 | Former general design code | Deleted from the B1 citation with effect from 1 December 2008. | Do not use for new work. Keep only for legacy buildings. |
| NZS 3404 (Steel structures) | Steel member and connection design | VERIFY. Parts 1 and 2:1997 is listed as current and sponsored. A revision is under consultation. The 2009 Part 1 has a note saying it is withdrawn, with Section 5 superseded by SNZ TS 3404:2018. | Confirm the steel edition accepted under the current B1 Verification Method before encoding its provisions. |
| SNZ TS 3404:2018 | Durability and corrosion of steelwork | Current. Provides a means of complying with B2 for steel. | Separate instance, linked to `Material` durability properties. |
| NZS 3101.1 and 2:2006 (Concrete structures) | Reinforced concrete design | Current. Sponsored. | Edition check needed for B1 citation. |
| B1/VM1 Second Edition (Structural design of buildings) | Verification method for building structure | Effective 28 July 2025. The first edition may be used only for consents submitted before 1 August 2026. | For new consents, use the second edition. |
| B1/AS1 Second Edition (Structural provisions for buildings) | Acceptable solution for houses and small buildings | Effective 28 July 2025. | Not for larger buildings. |
| B1/VM2 Second Edition | Geotechnical design of foundations | Second edition published. | Use for foundation provisions. |

## 3. Classes Instantiated

```
Jurisdiction:   New Zealand (MBIE, BCA)
DesignCode:     AS/NZS 1170.0, AS/NZS 1170.1, AS/NZS 1170.2, AS/NZS 1170.3,
                NZS 1170.5, NZS 3404 (VERIFY), SNZ TS 3404:2018, NZS 3101,
                B1/VM1, B1/AS1, B1/VM2
CodeEdition:    one per row in §2, with effectiveFrom and effectiveTo filled in
Building Code clauses (B1, B2) are CodeProvision with normativeStatus = Mandatory
```

Compliance pathway to `ComplianceRecord.method`:

| NZ pathway | `method` value (v0.2 companion) |
|---|---|
| Acceptable Solution (AS) | Prescriptive |
| Verification Method (VM) | Calculation (evidence = `DesignCheck` records that cite the VM's design standards) |
| Alternative Solution | Alternative (requires a `ComplianceWaiver`-style evidence record, supported by a documented evidence file) |

## 4. Changes to Existing Ontology (v0.1 and v0.2 companion)

1. `Building.riskCategory` is a US-style concept. For NZ, use `importanceLevel` (from AS/NZS 1170.0) and `annualProbabilityOfExceedance`. Keep `riskCategory` for other jurisdictions.
2. `Building.seismicDesignCategory` is a US-style concept. For NZ, use the NZS 1170.5 inputs: hazard factor Z, site subsoil class, structural performance factor, and ductility. Exact names and values come from the edition in use. VERIFY before encoding.
3. CC4 (compliance companion) says every mandatory provision needs a `ComplianceRecord`. In NZ, the mandatory items are the Building Code performance clauses. Each one needs a record whose `method` shows which route was used (AS, VM, or Alternative). Records do not attach to the standards themselves.
4. The v0.1 note on C4–C6 cites EN 1993-1-8 §5.2.2.5 for the rigid and pinned connection limits. The NZ equivalent is in NZS 3404, but the clause number was not confirmed. Leave `DesignCode` limit values blank for NZ until the clause is verified.
5. `DesignCode` gets `buildingCodeClause` as a new property, linking a standard to the Building Code clause that cites it (for example, B1/VM1 cites 1170 and NZS 3404).

## 5. Open Items (VERIFY before encoding)

1. Confirm the wind edition (AS/NZS 1170.2) cited by B1/VM1 second edition.
2. Confirm the steel edition (NZS 3404) accepted under the current B1 route, and whether the 1997 edition, the 2009 Part 1, or a new revision governs. Check the status of the ongoing revision consultation.
3. Confirm the concrete edition (NZS 3101) cited by the current VM.
4. Get the NZS 1170.5 parameter names and table values from the edition in use.
5. Confirm the importance level scheme (number of levels and their definitions) in AS/NZS 1170.0 §3.3.
6. Check whether the first B1/VM1 edition remains valid for any project still under consent before 1 August 2026. Current date is after that, so it should not be used for new consents.

## 6. Sources (public, checked December 2026)

- MBIE, B1 Structure acceptable solutions and verification methods (building.govt.nz).
- MBIE, B1/VM1 Second Edition, effective 28 July 2025, and the information note on the second edition.
- MBIE, B1/AS1 Second Edition, effective 28 July 2025.
- MBIE, Practice Advisory 9: significant changes in structural design, new loadings standards (AS/NZS 1170 suite, deletion of NZS 4203 from 1 December 2008).
- MBIE, acceptable solutions and verification methods, different ways to comply (building.govt.nz).
- Standards New Zealand, sponsored building standards list (NZS 1170.5:2004, NZS 3101.1&2:2006), and NZS 3404 pages, including the steel standard revision consultation.
- Codehub (MBIE), resource pages for AS/NZS 1170.0, 1170.1, 1170.2, NZS 1170.5, and NZS 3404.
- Standards Australia listings for AS/NZS 1170.1 and 1170.2.

## 7. Version

v0.2 NZ profile, companion draft. Not validated against a live NZ project. Next steps: resolve the VERIFY items in §5 with Standards NZ and MBIE, then encode the NZ instances and test CC2 to CC6 on one NZ steel frame and one NZ concrete frame.
