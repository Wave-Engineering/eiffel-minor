# Eiffel Minor — Component Evaluation Rubric (CER)

**Revision:** 1.0  
**Status:** Approved baseline for P1 candidate evaluation (2026-12-29).  
**Change history:** 0.1 — initial draft; 1.0 — approved without substantive changes to gates, criteria, weights, anchors or scoring rules.  
**Scope:** Printable Lab Rax frame sections, joins, equipment mounts and supporting components.  
**Parent:** [P1 Functional Requirements](01-functional-requirements.md), particularly FR-SEL-001–004.  
**Companion:** [Component Evaluation Record template](../evaluations/record-template.md).

## 1. Purpose

Evaluate competing solutions consistently, with equipment safety, mechanical reliability and thermal safety ahead of convenience. The CER is reusable beyond P1. P1 is an iterative learning effort, not qualification of a final rack design.

The unit of evaluation is a candidate for a defined functional role, including its required printed parts, hardware, device orientation, dependencies, material/profile assumptions and modifications. A 5U frame and a 3U frame may belong to one family, but the compatible assembled configuration must also be assessed. Do not compare unrelated roles as if interchangeable.

## 2. Lifecycle and decision model

1. Establish role, requirements, comparison group, common assumptions and applicable criteria before reviewing candidates.
2. Perform mandatory gate review.
3. Calculate weighted score and evidence coverage.
4. Record engineering findings, disposition, next actions and verification prerequisites.
5. Re-evaluate selected/alternate candidates as evidence becomes available. Preserve prior snapshots, rather than replacing research findings with hindsight.

Two required evaluation milestones for candidates that progress to physical exercise: desktop research and physical P1 exercise. Slicer/geometry review and fit checks may be recorded as intermediate snapshots. Rejected desktop candidates need not be printed. A selected design candidate is not automatically authorized for equipment installation or operation.

## 3. Mandatory gates

Each applicable gate has a state: PASS (sufficient evidence for the stated stage), FAIL (demonstrated noncompliance), or UNKNOWN (insufficient evidence). N/A is permitted only with documented rationale and applicability agreed before comparison. Record evidence, scope and remaining verification for each gate.

| Gate | Requirement | Minimum evidence / expected check | FRD trace |
|---|---|---|---|
| G01 | Equipment safety | No identified unacceptable damage, electrical, heat/material, sharp-edge or stability hazard; inspect load path and relevant manufacturer restrictions | Design priorities; FR-PWR-001–004, FR-PRINT-005 |
| G02 | Mechanical integrity | Frame, joins, mount and hardware appropriate to actual load; inspect material, orientation, fastening and stability. Confirm physical fit and safe representative dummy-load checks before loading valuable equipment | FR-MNT-007, FR-PRINT-004; P1 exit |
| G03 | Airflow / thermal safety | Document manufacturer clearances, vent locations and unobstructed paths; open-frame only. If guidance absent, record gap and required engineering assessment; representative thermal exercise after safe installation | FR-MNT-006, FR-THERM-001–003 |
| G04 | Dimensional fit | Actual device/connector envelope, usable U, rack depth, fastener and clearance geometry; check against relevant model revision, then physical fit | FR-RACK-002, FR-MNT-001–005 |
| G05 | Rack / assembly compatibility | Verify rail pitch, width, joining method, hardware and dependencies against the selected frame family; A/B combinations are not assumed interchangeable | FR-RACK-001–003, FR-SEL-001 |
| G06 | Retention | Appropriate support and retention; no unintended sliding, rotation, disengagement or migration during normal handling or cable servicing | FR-MNT-007; P1 exit |
| G07 | Connector accessibility | Envelope and physical access for every applicable external connector without moving/disconnecting unrelated devices or connectors | FR-MNT-004–005, FR-CBL-002–003 |

A FAIL blocks selection of that configuration for use regardless of score. A corrected configuration is a new revision and must be reassessed. UNKNOWN is not a pass; it may permit conditional research/printing of an unloaded sample only if that activity is safe. Before equipment installation, resolve applicable fit, structural, retention, electrical and access uncertainties necessary for safe installation. Before power-on, resolve applicable power and unobstructed airflow prerequisites. Tests that require operation (e.g. representative thermal behavior) remain explicitly pending until a controlled, monitored exercise; stop if unexpected heat, instability or other hazard appears. No desktop PASS establishes physical qualification. Never use valuable equipment as the first structural test load. No destructive or energized handling tests are required.

## 4. Weighted criteria

Score performance beyond the mandatory minimum using integers 0–4, with criterion-specific anchors. A gate pass alone does not imply a high score. The following default weights total 100; use for like-for-like comparisons.

| ID | Criterion | Weight | 0 — unacceptable performance | 1 — poor | 2 — adequate | 3 — good | 4 — excellent |
|---|---|---:|---|---|---|---|---|
| C01 | Mechanical reliability | 20 | Unsound or unusable structure/retention | Major rework needed | Suitable load path and retention; limited margin/features | Secure joints and retention; straightforward inspection | Demonstrably robust, stable, repeatable assembly with well-supported margins |
| C02 | Airflow / thermal behavior | 20 | Required vent path blocked | Significant routing/clearance rework | Required airflow preserved | Clear vent paths plus reasonable spacing and cable accommodation | Demonstrated effective unobstructed airflow under the defined use case; no avoidable recirculation/obstruction observed |
| C03 | Serviceability / accessibility | 15 | Routine connector/device access prevented | Major unrelated disassembly | Required access achievable; ordinary tools/effort | Easy independent device removal and cable access | All relevant service operations straightforward, repeatable and low-effort |
| C04 | Functional fit / compatibility | 15 | Wrong interface or device envelope | Major adaptation required | Fits intended configuration with documented minor adaptation or standard hardware | Native fit with useful tolerances and few dependencies | Verified fit and compatibility throughout intended assembly; no avoidable adapters or lost capacity |
| C05 | Printability / print time | 10 | Cannot be printed reliably on available printer | Extensive support, splitting or rework; unusually long | Printable with reasonable profile and effort | Low support/failure exposure and competitive sliced time | Reliable, efficient print geometry and demonstrably favorable total print time at required strength/fit |
| C06 | Assembly / required hardware | 8 | No viable assembly method | Complex build, obscure hardware or inaccessible steps | Ordinary tools and obtainable hardware; documented procedure | Few standard hardware types and straightforward sequence | Simple repeatable assembly, minimal special hardware and easy disassembly |
| C07 | Cable-management integration | 5 | Prevents safe routing/service | Significant routing rework | Allows compliant routing and strain relief | Useful reusable routing/anchor provisions | Clean independent routing, accessible retention and service slack without compromising airflow |
| C08 | Maintainability / editable CAD | 5 | Unrecoverable design or critical missing instructions | Difficult modification, sparse provenance | Usable mesh and sufficient documentation or manageable modifications | Editable source or well-documented dimensions and revision | Reproducible editable source, clear license/provenance and robust instructions |
| C09 | Material consumption | 2 | Excessive waste relative to viable alternatives | High mass/support waste | Reasonable mass for role and strength | Efficient mass/support use | Demonstrably low total material use without sacrificing required performance |

Use the anchor that the evidence supports, not projected improvements. Record actual measurements or specific observations substantiating each score. Intermediate anchors are not fractional. A score of 0 is an evidenced poor result, not missing evidence.

## 5. Scoring and uncertainty

For each applicable criterion i, weight w_i and integer rating r_i, earned points = w_i × r_i / 4.

Let W be the sum of applicable weights, K the sum of weights with known ratings, and E the sum of earned points for known ratings.

- Coverage = 100 × K / W.
- Lower bound = 100 × E / W.
- Upper bound = 100 × (E + W − K) / W.
- At full coverage, final score = lower bound = upper bound.
- With incomplete coverage, publish the interval and coverage, not a definitive point score. Unknown is neither zero performance nor an assumed average.
- Round displayed values to one decimal place; calculate with unrounded values. A criterion that genuinely does not apply is excluded from W only when its rationale is recorded and the same comparison-group applicability rules are used for all candidates. If W = 0, report not scorable.

Example (illustrative, not an evaluated part): if W = 100, K = 80 and E = 60, report 60.0–80.0/100, coverage 80.0%. A candidate with 85/100 at full coverage has a higher score than that entire interval, but still requires gate review. Overlapping intervals do not establish a reliable rank. Never rank across different roles, weight profiles or incompatible assumptions as though scores are equivalent. No automatic passing score is defined; gates and engineering disposition determine eligibility.

## 6. Evidence and comparable measurements

For every gate and scored criterion cite evidence IDs referencing source URL/model ID and revision, manufacturer documentation, measurement, slicer result, or physical observation. Record date, evaluator and evidence type:

- DOCUMENT: manufacturer specifications, designer instructions, CAD/model metadata or documented community report (distinguish primary and anecdotal).
- INSPECTION: measured dimensions, geometry review, observed connector paths or model analysis.
- SLICE: comparable slicer/version, printer, nozzle, material profile, orientation, layer height, walls, infill, supports, quantity, total time and mass including supports/brims.
- EXERCISE: physical sample, actual print settings, installation/handling observation, load or monitored operational test and results.

Anecdotes and unsourced claims alone do not establish safety. Grade evidence for the specific stage; label provisional findings and conflicting/missing data. Unknowns shall identify a resolution action. Record the entire required assembly, including hidden fasteners, supporting parts, print count, material and hardware. For time/mass comparisons use a common viable baseline and report candidate-specific optimized profiles separately. Compare the 0.4 mm and 0.6 mm nozzles on representative structural parts where useful, without changing strength or fit requirements. Define role-specific comparison assumptions (including workload and ambient conditions for thermal exercise) before scoring. Do not infer enclosed-rack thermal performance from P1 open-frame exercise.

## 7. Disposition and Plan A / Plan B

- SELECTED: preferred design candidate (Plan A); explicitly state remaining conditions and installation readiness.
- ALTERNATE: viable fallback candidate (Plan B); state compatibility, triggers for substitution, and remaining verification.
- PENDING: unresolved material evidence, unsuitable comparison basis, or decision not made.
- REJECTED: unsuitable configuration; retain its record and the reason.

A failed gate means REJECTED for the evaluated revision. UNKNOWN gates can only support PENDING or explicitly conditional design-candidate selections, never unrestricted use. A high score is not a certification. When ranking eligible alternatives, consider comparable scores, evidence coverage, unresolved risks and weighted priority; document reasons for overrides or ties. Prefer evidence quality over false precision. Select complete compatible frame/mount combinations; if an alternate needs different hardware or changes other mounts, list its downstream BOM/layout impacts. Record when no viable Plan B exists rather than inventing one.

## 8. Records and revision control

Every evaluated candidate gets its own record under evaluations/, with immutable candidate ID, source revision, role, rubric revision, stage, criterion/gate evidence, score or score interval, coverage, engineer findings, defects, required changes, disposition and follow-up. Store screenshots or original/licensed artifacts with provenance where useful; otherwise link to sources. Keep dated research and exercise snapshots; changes to model, assumptions, or rubric revision trigger reassessment, not silent rescoring. Baseline weights and criterion applicability before candidate research. If P1 reveals deficiencies in the CER, document and revise it prospectively; preserve original records and identify comparisons recalculated under the revised rubric.
