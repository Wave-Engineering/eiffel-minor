# Eiffel Minor — P1 Candidate Component Inventory (CCI)

**Revision:** 0.1  
**Status:** Draft for review — research scope, not a selected BOM.  
**Date:** 2026-12-30  
**Inputs:** [FRD v0.2](01-functional-requirements.md), [Interface / Connection Matrix v0.1](02-interface-connection-matrix.md), [CER v1.0](https://github.com/Wave-Engineering/eiffel-minor/blob/d19b630eecb41c12d9163d299329fa2eada8f90d/docs/03-component-evaluation-rubric.md), [evaluation record template](../evaluations/record-template.md).

## 1. Purpose and scope

Identify the functional roles, existing assets, interfaces, supporting hardware and consumables for which research or verification is required. This is the input to component discovery, not a purchasing authorization, final layout or statement that a model fits. P1 remains an open-frame, safety-first learning platform. The provisional 8U (5U + 3U) configuration and five mounting groups are design hypotheses.

The CCI identifies roles, not SKUs. A single candidate may satisfy several roles; a role can require several parts. Quantities express functional need, not final printed/purchased quantities. Do not count an integrated accessory twice. Preserve role IDs across revisions and map them to candidate records and selected BOM lines.

### Research classifications

- **Critical:** seek at least two credible printable solutions (prospective Plan A and Plan B); evaluate each with CER v1.0. No requirement to force two independent model listings if a parameterized family, alternate configuration or documented custom adaptation is the genuine alternative. Identify common dependencies and failure modes.
- **Supporting:** resolve through the chosen assembly or separate research; apply CER to independently evaluated printable candidates. Seek a fallback where absence would block the build.
- **COTS:** verify specification, fit, provenance/ratings and availability. Prefer reuse when suitable; identify alternatives when necessary. CER is scoped to printable components, not electrical products.
- **Existing:** confirm exact revision, condition and interface before relying on it.
- **Conditional:** include in research coverage, but purchase/print only if required by the chosen design or prototype findings.

No Plan A or Plan B is actually selected by this document. Candidate IDs are stable and independent of eventual rank (e.g. CCI-MNT-01-C001).

## 2. Existing equipment and reference data

Record the exact model/revision from device identification, labels, measurements and manufacturer documentation; product listing names alone may be ambiguous. Preserve evidence references in candidate records.

| Asset | Qty | Verification required | Supplied reference |
|---|---:|---|---|
| G11 | 1 | Housing envelope, mass, vent and port map, adapter ratings and plug | [GMKtec listing](https://a.co/d/0hmugRnb) |
| SER5 | 1 | Exact submodel, envelope, mass, vent and port map, adapter ratings and plug | [Beelink listing](https://a.co/d/01W9jJEO) |
| SSD-G11, SSD-SER5 | 2 | Each drive generation, enclosure dimensions, connector, actual interface capability, existing supplied cable | SanDisk Extreme drives; exact SKU TBD |
| GOFANCO | 1 | Exact model, enclosure, integral vs detachable leads, display input/output modes and power | [gofanco listing](https://a.co/d/0eBiksOK) |
| J3011 | 1 | Enclosure revision, mass, vent and port map, power supply | [Seeed J3011](https://www.seeedstudio.com/reComputer-J3011-p-5590.html) |
| SW1 | 1 | TL-SG108 hardware revision, dimensions, mounting points, port orientation and power | [TP-Link TL-SG108](https://www.tp-link.com/us/home-networking/8-port-switch/tl-sg108/) |
| PI2 | 1 | Pi 2B revision, bare PCB vs existing case, standoff/connector geometry, power | Raspberry Pi 2B |
| OEM adapters and leads | TBD | Inventory and inspect supplied adapters, integral leads, mains plug orientation, physical envelope and label ratings | Actual equipment |
| Existing Anker 8-in-1 | 1 candidate | Exact SKU, AC outlet spacing/count, USB output limits with concurrent loads, condition | Operator inventory; not presumed adequate |
| External display(s), upstream LAN, facility AC | TBD | Number/resolution/refresh of displays, boundary path, existing cables, facility supply | Operator confirmation |

P1S printer, currently recorded 0.4 mm stainless nozzle, other available nozzles, and PETG are existing/available or proposed resources, not components of the rack. Confirm that the recorded printer configuration remains current before slicing. Do not use historical estimated equipment dimensions as verified measurements.

## 3. Printable component roles

### 3.1 Frame system

| Role ID | Functional role / nominal quantity | Constraints and key dependencies | Research targets (not selections) | FRD trace |
|---|---|---|---|---|
| CCI-FRM-01 | 5U frame section / 1 provisional | Open frame, P1S-printable, compatible with FRM-02/03 and selected mounts, load path/fastening documented | Critical: native 5U variant vs alternate family/configuration | FR-RACK-001–005, FR-PRINT-001–006 |
| CCI-FRM-02 | 3U frame section / 1 provisional | Same compatible interface and footprint as FRM-01; no arbitrary mesh scaling | Critical: native 3U/parametric variant vs alternate compatible arrangement | FR-RACK-001–005, FR-SEL-001 |
| CCI-FRM-03 | Section join / 1 interface provisional | Structural connection, correct alignment/pitch, fastener access and assembled stability | Critical if distinct: designed join vs viable alternate complete frame system | FR-RACK-003–005, FR-MNT-007 |
| CCI-FRM-04 | Base/feet and anti-slip support / 1 system | Stable footprint, non-slip and load-bearing; count derives from frame | Supporting: integrated base/feet vs compatible separate base | FR-RACK-004, FR-MNT-007 |
| CCI-FRM-05 | Top/bottom structural crossmembers, bracing and rail/posts / as specified by frame | All structurally required pieces retained; no decorative panel substitution for bracing | Supporting: complete native frame parts; alternate family supplied equivalent | FR-RACK-003–005, FR-PRINT-004 |
| CCI-FRM-06 | Complete frame configuration / 1 assembled system | Actual usable rack height/depth, all joins, mount interfaces, weight and center of gravity, handling and assembly dependencies | Critical: compatible end-to-end Plan A and Plan B frame systems; compare 5U+3U against other viable open-frame arrangements if justified | FR-RACK-001–005, FR-MNT-007, FR-SEL-001–004 |

**Frame decision rule:** determine whether 3U and 5U are published variants of the same family, independently generated from parametric source, or separate models. Verify permissible stacking and geometry; do not assume version compatibility from naming. Compare complete systems including all printed parts and purchased hardware. If the alternate frame changes the mount interface, produce a compatibility matrix and record the required alternate mounts/hardware. A second listing with identical dependencies is not necessarily an independent fallback.

### 3.2 Equipment mounts

| Role ID | Functional assembly / nominal qty | Constraints / dependencies | Research targets (not selections) | FRD trace |
|---|---|---|---|---|
| CCI-MNT-01 | G11 + SSD-G11 / 1 | Provisional 2U; host and SSD secure, unobstructed vents, independent servicing, short storage link USB-001 | Critical: dedicated model with integrated/separate SSD holder vs universal ventilated tray with positive retention | FR-MNT-001–007, FR-USB-002 |
| CCI-MNT-02 | SER5 + SSD-SER5 / 1 | Provisional 2U; exact SER5 variant; USB-002 and VID-001 access, colocate near GOFANCO where practical | Critical: dedicated model with SSD retention vs universal ventilated tray/retention assembly | FR-MNT-001–007, FR-LAYOUT-002–003 |
| CCI-MNT-03 | J3011 / 1 | Provisional 2U; actual enclosure vent/connector paths and retention | Critical: exact enclosure mount vs ventilated universal tray with secure restraint | FR-MNT-001–007, FR-THERM-003 |
| CCI-MNT-04 | TL-SG108 / 1 | Provisional 1U; correct revision, accessible all active/unused ports, power jack, Ethernet cable exits | Critical: dedicated 10-inch mount vs compatible tray/cradle | FR-MNT-001–007, FR-LAYOUT-004, FR-NET-001 |
| CCI-MNT-05 | PI2 + GOFANCO / 1 group | Provisional shared 1U; suitable PCB standoffs or case retention, no contact with exposed PCB conductors; GOFANCO securely retained and close to SER5 | Critical: configurable shared tray vs separate modular mounts or shared universal tray with independent retainers | FR-MNT-001–007, FR-LAYOUT-002–003 |
| CCI-MNT-06 | SSD retention / 2 | Each SSD remains attached to its own host assembly; accessible USB and no vent blockage | Supporting: integrated retention in MNT-01/02 vs separate reusable cradle; evaluate same design for both only if drive envelopes match | FR-MNT-003, FR-MNT-005–007 |
| CCI-MNT-07 | Pi case/standoffs and GOFANCO retention / 1 each | Exact device geometry; mechanically independent retention and safe PCB mounting | Supporting: integrated MNT-05 features vs reusable brackets/cradles | FR-MNT-005–007 |

The five primary groups are candidates, not fixed rack-out assignments. Additional internal or external mounting capacity may be needed. Investigate orientation and cable connector overhang before assigning U. Do not force multiple peripherals to share space if airflow/serviceability suffers.

### 3.3 Power and cable-management support

| Role ID | Role / nominal qty | Constraints and dependencies | Research targets | FRD trace |
|---|---|---|---|---|
| CCI-SUP-01 | COTS power strip retention / 1 if rack-mounted | Exact PDU1 dimensions, outlet/switch access, cord strain relief; exterior/adjacent placement permissible; no modification to mains components | Conditional: compatible exterior bracket, reusable restraint, or safe adjacent location | FR-PWR-001–004 |
| CCI-SUP-02 | Adapter/brick retention / as required | Fit actual OEM adapters; ventilation, labeling, no pressure on plugs/leads | Supporting: shared ventilated tray vs individual reusable retainers | FR-PWR-004, FR-THERM-003 |
| CCI-SUP-03 | Reusable cable routing / as required | Independent cable servicing, appropriate bend radius, no blocked vents; route AC/DC/network/USB/video sensibly | Supporting: printed clips/guides/comb/rails vs removable straps/anchors | FR-CBL-001–004, FR-LAYOUT-003 |
| CCI-SUP-04 | Rack boundary cable retention / as required | LAN, AC, HDMI exits, movement/service slack; no connector loads | Supporting: compatible guide/anchor vs reusable strap | FR-CBL-003–004, FR-NET-004 |
| CCI-SUP-05 | Cable ID / label carrier / as required | Unique ID readable at both ends, replaceable; color supplementary only | Supporting: reusable clip/tag vs suitable removable labels | FR-CBL-005 |
| CCI-SUP-06 | Fit/test coupons or dummy-load fixtures / as needed | Use unloaded fit checks and safe representative dummy loads before valuable equipment | Conditional: join/fastener/fit samples derived from chosen geometry | FR-PRINT-004, P1 exit, CER G02 |

Cosmetic enclosure panels, rack fans, centralized DC hardware and their custom mounts are deferred (fans may be added if P1 findings justify them). Do not include deferred purchases in the initial BOM.

## 4. Purchased mechanical hardware and print resources

Exact counts and specifications derive from selected candidate model revisions, not assumed fastener standards. Audit each assembly for required hardware and tools before selection.

| Role ID | Role | Qty | Resolution / alternatives | FRD trace |
|---|---|---|---|---|
| CCI-HW-01 | Structural frame/join fasteners | TBD | Diameter, pitch, length, head, material/strength, washers/nuts, insert geometry; follow selected design | FR-RACK-003, FR-MNT-007 |
| CCI-HW-02 | Rail/mount attachment fasteners | TBD | Verify rail interface and engagement, insert/nut system and tool clearance | FR-MNT-004–007 |
| CCI-HW-03 | Device attachment and PCB standoffs | TBD | Device-approved attachment points, screw lengths and suitable Pi standoffs | FR-MNT-005–007 |
| CCI-HW-04 | Reusable restraints, non-slip pads and anchors | TBD | Compatible straps/clips/pads; no destructive cable management | FR-CBL-004, FR-MNT-007 |
| CCI-HW-05 | Assembly and inspection tools | TBD | Identify existing hex drivers, insert installation tools if applicable, calipers, appropriate inspection tools, safe dummy-load provisions | FR-PRINT-004, assembly runbook |
| CCI-MAT-01 | Structural/mount filament | TBD | PETG provisional; validate material/profile per geometry and expected temperature/load; record mass incl. supports/brims and planned waste allowance | FR-PRINT-001–006 |
| CCI-MAT-02 | Printer/nozzle/profile | 1 viable setup per print group | Compare representative actual 0.4/0.6 slices with common strength/fit constraints; record total time/mass and nozzle choice | FR-PRINT-002–004 |

Record consumables separately from reusable existing tools; no nozzle change or material purchase is authorized by the CCI.

## 5. Electrical and connection research coverage

Map each existing connection ID exactly once to a research role below. Preserve the original matrix as the canonical endpoint specification. Each ID is a logical link, not necessarily a detachable or new cable. Confirm whether the supplied cable/lead can be reused before looking for replacements. Verify exact connector and protocol, actual endpoints, power requirements, vendor ratings, physical connector envelope, installation/routed length and label/color. Do not equate USB-C connector shape with bandwidth or power support. No custom mains wiring or centralized DC design in P1.

| Research role | Connection IDs | Provisional links | Research/specification task | FRD trace |
|---|---|---:|---|---|
| CCI-CAB-01 | NET-001, NET-002, NET-003, NET-004 | 4 | Rack-local Ethernet; verify usable NIC/switch rate, appropriate category/construction, plug/boot clearance, lengths/ports | FR-NET-001–004 |
| CCI-CAB-02 | NET-005 | 1 | Uplink; same interface checks, boundary exit and external path/service slack | FR-NET-001–004 |
| CCI-CAB-03 | USB-001 | 1 | G11 SSD; verify host/SSD connector, mutually supported data rate, bus power, viable cable length | FR-USB-001–002 |
| CCI-CAB-04 | USB-002 | 1 | SER5 SSD; independently verify host/SSD connector, data and power | FR-USB-001–002 |
| CCI-CAB-05 | VID-001 | 1 | SER5-to-GOFANCO DP path; verify exact ports/protocol, display requirements and whether input lead is integral | FR-USB-003, FR-LAYOUT-002–003 |
| CCI-CAB-06 | VID-002, VID-003 | 1 + 1 optional | HDMI display paths; confirm count, resolution/refresh and required bandwidth, boundary lengths | FR-USB-003 |
| CCI-CAB-07 | PAC-001 | 1 | Facility feed; existing PDU mains plug/lead, rated capacity and reach | FR-PWR-001–004 |
| CCI-CAB-08 | PAC-002, PAC-003, PAC-004, PAC-005, PAC-006 | 4 + 1 optional | AC supply inputs; actual OEM plugs, integral/detachable leads, outlet spacing and additional USB supply if needed | FR-PWR-001–004 |
| CCI-CAB-09 | PDC-001, PDC-002, PDC-003, PDC-004 | 4 | OEM DC leads; inspect ratings, connector fit/polarity, length and routing; retain suitable OEM supplies, do not assume shared voltage compatibility | FR-PWR-001–004 |
| CCI-CAB-10 | PDC-005, PDC-006 | 2 | Pi and GOFANCO low-voltage feeds; confirm connector and sustained voltage/current for each, shared supply concurrent capacity or separate suitable supply | FR-PWR-002–004 |

Coverage: 22 logical links = 20 anticipated + 2 conditional (VID-003 and PAC-006). Anticipated links remain subject to confirmation. Four expected AC-powered device adapters plus any additional USB supply or dedicated Pi supply; facility feed is not a PDU receptacle. Update the connection matrix if verification discovers additional/missing links.

| Role ID | Power equipment | Qty | Research target / constraints |
|---|---|---|---|
| CCI-PWR-01 | Commercial AC distribution (PDU1) | 1 solution | Existing Anker assessment vs suitable COTS alternative, including adequate simultaneous rating, safety listing appropriate to location, outlet spacing for actual plugs, reach, safe mounting/location; additional USB supply outlet if needed |
| CCI-PWR-02 | USBPWR1 / dedicated low-voltage supplies | TBD | Existing appropriate supply vs suitable COTS alternative; concurrent sustained output per port and total; confirm Pi/GOFANCO required power and actual connector |
| CCI-PWR-03 | Existing OEM power adapters | 4 anticipated | Verify G11, SER5, J3011 and SW1 adapters against actual device labels and condition; replacement only if needed |

Power selection is contingent on exact device requirements and supplier documentation. Cable lengths and color/label choices follow layout and actual routing measurements, not a guessed U-distance.

## 6. Research execution and evidence package

### Pass 0 — establish comparison basis
- Confirm or request measurements of exact hardware: model labels, dimensions including connectors, masses, vents and mounting geometry. Identify missing manufacturer requirements; mark unknowns explicitly.
- Define comparison groups by role/configuration; a frame family is compared as a complete system, with sub-role coverage. For each printable comparison group, document common assumptions (printer, material/profile, installed devices, loads, access, layout constraints), criteria applicability and any N/A rationale **before candidate scoring**. Use CER v1.0 default weights and anchors; no post-hoc reweighting.
- Start a compatibility/dependency ledger (frame family × subassemblies/mounts, interface, fasteners, required changes, evidence/state). Record any coupled decisions.

### Pass 1 — locate and evaluate printable candidates
- Search official designer sources, MakerWorld, Printables and other legitimate model repositories. Prefer exact documented support, editable source and reproducible instructions. Capture direct model URL, platform ID, author, version/file names, release/retrieval date, license and available artifacts. Do not redistribute third-party files without permission.
- Seek Plan A/B options for critical roles in §3. For supporting roles, explicitly identify integrated coverage or evaluate separate candidates as needed. Document searches that fail and assess credible custom modifications or universal alternatives rather than fabricating exact mounts.
- File one CER evaluation record for every candidate actually evaluated, with candidate ID, scope, gate states, score/interval, evidence coverage, notes and disposition. Preserve rejected and pending records. Desktop scores are provisional; confirm geometry/print evidence before ranking when needed and physical readiness before installation.
- Surface a compact candidate comparison/selection index linked to full records; report conditional choices, cross-family dependencies, missing evidence and fallback viability. Do not treat a popularity count, render, or anecdote as proof of mechanical/thermal fitness.

### Pass 2 — derive physical layout and supporting specifications
- Evaluate whole candidate frame + mount combinations; resolve actual U, depth, port/vent orientation, service envelopes and movement/handling. Include power retention and external boundary routing.
- Map cable routes and measure/estimate lengths with bend allowance and service slack; flag estimates for physical confirmation before purchase. Select cable labeling/color schema.
- Verify COTS products and hardware specifications against the chosen models, device labels and manufacturer documentation. For cable/product alternatives prefer suitable existing items first, then primary and alternate purchasable options where meaningful. Do not buy merely to obtain preferred color.

### Pass 3 — handoff to BOM / print plan / runbook
- Map every role to selected BOM line(s), integrated coverage, existing/reused item, deferred or not applicable with reason. Quantify all printed pieces, hardware, cables, supplies and consumables. Record exact identifiers and quantities; distinguish required vs optional and existing vs new.
- Derive assembly dependencies and cautionary notes; identify remaining gates, fit coupons, representative slicing and safe physical evaluation actions. Preserve as-designed vs as-exercised data and update relevant upstream documentation when findings warrant.

## 7. Research completion conditions (not P1 acceptance)

- Every role in scope is accounted for, with unresolved items explicitly identified and assigned follow-up; no silent omissions.
- Both preferred and alternate complete frame/mount configurations are identified where viable, or an evidence-backed gap is recorded. Related parts have compatible interfaces or documented adaptations.
- Each evaluated printable candidate has a CER v1.0 record and a surfaced score or interval with coverage and gate status.
- All 22 original connection IDs are covered, with revisions to the matrix if needed; unresolved specifications are not disguised as confirmed SKU choices.
- Research deliverables include source provenance, dependencies, estimated vs measured quantities, and conditions for safe printing/installation/power-on.
- Procurement-ready BOM, final layout and actual slicing results are downstream work, not falsely claimed complete by research.

## 8. Open decisions before committing to research outcomes

1. Exact physical hardware revisions/measurements and whether Pi is bare board or cased.
2. Number and target modes of connected displays; gofanco cable construction.
3. Existing OEM adapters/cables and Anker model/available output.
4. Frame family and whether 5U/3U are interoperable variants; mount compatibility and overall depth.
5. Whether SSDs or small peripheral mounts are integrated or separate; final grouping/U distribution.
6. Whether power distribution and adapter retention reside inside, outside or adjacent to the rack.
7. Viable print profiles, actual measurements/slice outputs, rack boundary cable routes and finished lengths.
8. Review FRD and matrix draft status; amend explicit assumptions as new evidence arrives before final design/BOM approval.

Custom centralized DC power, panel/enclosed thermal testing, rack telemetry and final rack optimization remain Day 2. The go-forward design shall retain the FRD's 25% additional usable capacity requirement; it is not a mandatory P1 capacity reservation.
