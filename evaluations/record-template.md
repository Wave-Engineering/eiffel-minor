# Component Evaluation Record — template

**Template revision:** 1.0  
**Default rubric:** [CER v1.0 baseline](https://github.com/Wave-Engineering/eiffel-minor/blob/d19b630eecb41c12d9163d299329fa2eada8f90d/docs/03-component-evaluation-rubric.md). Record the actual rubric revision used in each snapshot; do not silently migrate historical evaluations.

Copy to evaluations/frames/ or evaluations/mounts/ (or another role directory). One record per candidate/configuration; retain dated snapshots. See [CER](../docs/03-component-evaluation-rubric.md) (from copied subdirectories, use the appropriate relative path).

## Candidate identity

| Field | Value |
|---|---|
| Candidate ID (stable; not A/B rank) | TBD |
| Functional role / comparison group | TBD |
| Model title, creator, platform, model ID, URL | TBD |
| Model revision, file names, retrieval date | TBD |
| License / editable source availability | TBD |
| Exact hardware / device variant and orientation | TBD |
| Frame family / U assignment assumptions | TBD |
| Required printed parts, quantities and joins | TBD |
| Required fasteners/inserts/tools and quantities | TBD |
| Dependencies and modifications (revision or diff) | TBD |
| Source or artifact references | TBD |

## Evaluation snapshot — repeat for each stage

| Field | Value |
|---|---|
| Date / evaluator | TBD |
| Stage (research, inspection/slice, physical exercise) | TBD |
| Candidate configuration revision | TBD |
| CER revision | 1.0 (verify against rubric used) |
| Requirements / comparison assumptions | TBD |
| Applicability profile / weights and rationale | CER default; TBD |
| Prior snapshot or superseded configuration | TBD |

### Evidence register

| ID | Type | Source, version/date or test context | Observation/result and limitations |
|---|---|---|---|
| E01 | TBD | TBD | TBD |

### Mandatory gate review

| Gate | State (PASS/FAIL/UNKNOWN/N/A) | Evidence IDs | Finding / remaining verification |
|---|---|---|---|
| G01 Equipment safety | UNKNOWN | — | TBD |
| G02 Mechanical integrity | UNKNOWN | — | TBD |
| G03 Airflow / thermal safety | UNKNOWN | — | TBD |
| G04 Dimensional fit | UNKNOWN | — | TBD |
| G05 Rack / assembly compatibility | UNKNOWN | — | TBD |
| G06 Retention | UNKNOWN | — | TBD |
| G07 Connector accessibility | UNKNOWN | — | TBD |

### Weighted evaluation

| Criterion | Weight | Rating (0–4, UNKNOWN, N/A) | Earned points | Evidence IDs / anchor justification |
|---|---:|---|---:|---|
| C01 Mechanical reliability | 20 | UNKNOWN | — | TBD |
| C02 Airflow / thermal behavior | 20 | UNKNOWN | — | TBD |
| C03 Serviceability / accessibility | 15 | UNKNOWN | — | TBD |
| C04 Functional fit / compatibility | 15 | UNKNOWN | — | TBD |
| C05 Printability / print time | 10 | UNKNOWN | — | TBD |
| C06 Assembly / required hardware | 8 | UNKNOWN | — | TBD |
| C07 Cable-management integration | 5 | UNKNOWN | — | TBD |
| C08 Maintainability / editable CAD | 5 | UNKNOWN | — | TBD |
| C09 Material consumption | 2 | UNKNOWN | — | TBD |

| Score summary | Value |
|---|---|
| Applicable weight W | 100 (confirm) |
| Known weight K | 0 |
| Earned points E | 0 |
| Evidence coverage | 0% |
| Score or interval /100 | 0–100 (not a point score) |
| Gate eligibility | Pending |
| Disposition | PENDING |
| Installation / power-on readiness | Not established |

### Engineering findings

- Observed strengths:
- Defects, risks, unknowns:
- Modifications / configuration changes required:
- Detailed engineering judgment; explain deviations from score-based rank:
- Plan A/B compatibility and downstream layout/BOM impacts:
- Applicable N/A rationale:

### Slicing and physical observations (when available)

Record measured envelope/U/clearances, print count, slicer/version, printer, nozzle, material, profile, orientation, layers, walls, infill, supports, time and total mass including waste, required hardware, dimensional/fit results, safe unloaded/dummy-load checks, retention/access observations, and monitored representative thermal exercise (workload, ambient, duration, observed temperatures/limits, issues). Link evidence; never infer enclosed performance from open-frame tests.

### Follow-up and disposition

| Action / unresolved condition | Owner | State | Required before | Evidence / result |
|---|---|---|---|---|
| TBD | TBD | Open | TBD | TBD |

- Selected / alternate / pending / rejected, reason:
- If alternate: substitution trigger and required changes:
- Readiness restrictions and stop conditions:
- Recommendation for go-forward design / lessons learned:

Append another dated snapshot when evidence changes. Preserve original scores and research observations. Unknown is not an evidenced zero; N/A requires documented, shared comparison-group rationale.
