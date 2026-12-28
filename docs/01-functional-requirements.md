# Eiffel Minor — P1 Functional Requirements
Revision 0.2 — agreed direction; implementation details remain open.

## Purpose
P1 is an iterative learning platform, not qualification of a predetermined final design. Propose mounting locations, exercise and modify the rack safely, record findings, and derive a recommended permanent equipment map and go-forward design.

## Priorities
1. Equipment safety
2. Mechanical reliability
3. Airflow and thermal safety
4. Functional correctness
5. Serviceability
6. Cable management
7. Ease of assembly/disassembly
8. Print time
9. Material consumption
10. Appearance

## Equipment
G11 (GMKtec), SER5 (Beelink), two SanDisk Extreme SSDs (one permanently associated with each PC), gofanco display adapter associated with SER5, Seeed reComputer J3011, TP-Link TL-SG108, Raspberry Pi 2B, COTS power distribution. Exact hardware revisions and interfaces must be verified.

## Rack
- FR-RACK-001: Use Lab Rax 10-inch ecosystem.
- FR-RACK-002: Target 8U provisionally; derive actual capacity from fit and serviceability. Go-forward design shall provide at least 25% additional usable capacity above occupied U, rounded up to whole U.
- FR-RACK-003: Prefer modular sections; 5U + 3U is a candidate, not a mandate.
- FR-RACK-004: Start open-frame; defer panel installation and enclosed thermal experiments. Open-frame results shall not be represented as enclosed thermal validation.
- FR-RACK-005: Permit future expansion, mount replacement, cooling and power changes.

## Mounting
- FR-MNT-001: Propose secured locations for all equipment; iterate during P1.
- FR-MNT-002: Evaluate five candidate assemblies: G11/SSD, SER5/SSD, J3011, switch, Pi/gofanco. Groupings may change.
- FR-MNT-003: Associated peripherals shall be colocated with their hosts where practical; document exceptions and rationale.
- FR-MNT-004: Devices shall be removable without substantial unrelated disassembly.
- FR-MNT-005: Operators shall access, insert and remove any external connector on any device face without disconnecting or displacing unrelated connectors or devices. Includes but is not limited to Ethernet, USB, DP, HDMI and power. Movement of the serviced cable and its reusable retention is permitted.
- FR-MNT-006: Ventilation shall comply with applicable manufacturer airflow and clearance requirements for all installed devices; missing guidance shall be documented.
- FR-MNT-007: Retain devices securely during normal handling and cable servicing.

## Layout
- FR-LAYOUT-001: Defer U assignments until mount geometry and interfaces are understood.
- FR-LAYOUT-002: Favor proximity of directly connected devices.
- FR-LAYOUT-003: Minimize unnecessary crossing of AC, DC, Ethernet, USB and video paths.
- FR-LAYOUT-004: Position switch for aggregate routing and access.
- FR-LAYOUT-005: Allow clearance for cooling and service; unused space is acceptable.

## Network and peripherals
- FR-NET-001: Provide wired connectivity through TL-SG108.
- FR-NET-002: Select best-fit patch lengths from routed distances.
- FR-NET-003: Specify appropriate Ethernet category and construction.
- FR-NET-004: Include service slack and bend allowances.
- FR-USB-001: Specify connectors at both ends, protocol, data rate, power, PD, alternate modes and active/passive construction as applicable.
- FR-USB-002: SSD links shall support maximum mutually supported practical data rate.
- FR-USB-003: Video links shall support required resolution, refresh and protocol.

## Power
- FR-PWR-001: Use COTS power distribution and suitable adapters; custom DC distribution is Day 2.
- FR-PWR-002: Verify outlet count, spacing and simultaneous load.
- FR-PWR-003: Verify USB supply voltage and sustained current.
- FR-PWR-004: Secure or controllably locate distribution and adapters.
- FR-PWR-005: Preserve future DC distribution options where practical.

## Cable management
- FR-CBL-001: All cables shall be identifiable and serviceable.
- FR-CBL-002: Replace individual cables without unrelated disassembly.
- FR-CBL-003: Avoid connector strain and inappropriate bend radii.
- FR-CBL-004: Use only non-destructive, reusable management solutions, such as hook-and-loop ties, clips, combs, guides and reusable anchors. Examples are not an allowlist.
- FR-CBL-005: Develop and exercise a unique cable identification schema with endpoint and function information. Color shall supplement, never replace, labels; do not sacrifice cable specification for color.

## Thermal
- FR-THERM-001: Begin with device cooling and unrestricted ambient airflow.
- FR-THERM-002: Rack-level fans are optional pending findings.
- FR-THERM-003: Mounts and cables shall not obstruct required vents.

## Printing
- FR-PRINT-001: Target Bambu Lab P1S.
- FR-PRINT-002: Available nozzles: 0.2/0.4 stainless, 0.4/0.6/0.8 hardened, 0.4 ObXidian HF (maintenance needed).
- FR-PRINT-003: Current nozzle 0.4 stainless; compare actual slices with 0.6 before changing.
- FR-PRINT-004: Optimize speed without compromising strength, fit or accuracy.
- FR-PRINT-005: PETG preferred provisionally; validate material suitability.
- FR-PRINT-006: Favor independently printable parts to limit failure cost.

## Candidate evaluation
- FR-SEL-001: Seek Plan A and viable Plan B for each critical frame and mount assembly; record gaps.
- FR-SEL-002: Produce a reusable rubric before research. Compare safety, strength, fit, retention, airflow, serviceability, compatibility, print time/material, hardware, assembly, documentation and editable source availability.
- FR-SEL-003: Prefer editable source for modifications where practical.
- FR-SEL-004: File and surface a score, criterion-level evidence, engineering findings, defects, modifications and disposition for every evaluated candidate. Safety failures cannot be offset by aggregate score.

## BOM
Account for frame sections, joins, feet, top structure, mounts, cable and power retention, screws, inserts, nuts, washers, standoffs, cables, adapters, distribution and filament. Identify existing versus purchased versus printed items, quantities, exact model IDs, compatibility, specifications, routed lengths, color and labels. Record print mass/time estimates.

## Assembly runbook
Cover preparation, printing, inspection, hardware installation, frame and mount assembly, equipment, power, network, peripherals, cable management, initial power-on and safe exercise. Identify dependencies explicitly. Place CAUTION warnings before hazardous or irreversible steps; include NOTE and TIP callouts where useful.

## P1 exercise and exit criteria
These are safety and learning checks, not final-design qualification. All equipment shall have secured locations; no unintended sliding, rotation, disengagement or migration during normal handling. No cable-supported devices. Verify stability, safe simultaneous power, intended network and SSD operation, video path and representative thermal load. All cables shall be traceable; all devices removable without unreasonable disassembly; all service connections and adapters accessible. Record deviations, corrective iterations and unresolved risks before recommending a go-forward design.

## Deferred
Custom DC distribution, redundancy, UPS, remote switching, telemetry, elaborate cooling, cosmetic panels, filtration, final density and aesthetics. Panel thermal testing remains a separate future experiment.

## Deliverables and sequence
FRD → connection matrix → evaluation rubric → candidate inventory/research → evaluation records → physical layout → cable identification/color scheme → BOM → print plan → assembly runbook → exercise plan → lessons learned → proposed go-forward design. Iterate upstream documents when evidence changes assumptions.
