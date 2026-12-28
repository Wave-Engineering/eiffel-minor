# P1 Interface / Connection Matrix
Revision 0.1 — baseline candidate. Defines logical links, not purchased cables.

## Device identifiers
G11, SER5, SSD-G11, SSD-SER5, GOFANCO, J3011, PI2, SW1 (TL-SG108), PDU1 (COTS distribution), USBPWR1 (optional shared supply), LAN-UP, DISP-A, DISP-B. Verify exact hardware revisions.

## States
Confirmed = explicitly established relationship; derived = architectural assumption; optional = conditional; TBD = unverified property; deferred = out of P1. Relationship confirmation does not establish electrical specifications.

## Connection inventory
All lengths and physical port assignments TBD. Permanent unless noted.

| ID | Source | Destination | Purpose/interface | State |
|---|---|---|---|---|
| NET-001 | G11 | SW1 | Ethernet | Derived |
| NET-002 | SER5 | SW1 | Ethernet | Derived |
| NET-003 | J3011 | SW1 | Ethernet | Derived |
| NET-004 | PI2 | SW1 | Ethernet | Derived |
| NET-005 | SW1 | LAN-UP | Ethernet uplink, boundary | Derived |
| USB-001 | G11 | SSD-G11 | Storage and bus power | Confirmed; spec TBD |
| USB-002 | SER5 | SSD-SER5 | Storage and bus power | Confirmed; spec TBD |
| VID-001 | SER5 | GOFANCO | DisplayPort | Confirmed; spec TBD |
| VID-002 | GOFANCO | DISP-A | HDMI, boundary | Derived |
| VID-003 | GOFANCO | DISP-B | HDMI, boundary | Optional |
| PAC-001 | Facility AC | PDU1 | Mains, boundary | Derived |
| PAC-002 | PDU1 | G11 PSU | AC | Derived |
| PAC-003 | PDU1 | SER5 PSU | AC | Derived |
| PAC-004 | PDU1 | J3011 PSU | AC | Derived |
| PAC-005 | PDU1 | SW1 PSU | AC | Derived |
| PAC-006 | PDU1 | USBPWR1 | AC | Optional |
| PDC-001 | G11 PSU | G11 | DC | TBD |
| PDC-002 | SER5 PSU | SER5 | DC | TBD |
| PDC-003 | J3011 PSU | J3011 | DC | TBD |
| PDC-004 | SW1 PSU | SW1 | DC | TBD |
| PDC-005 | USBPWR1 or dedicated supply | PI2 | USB power | TBD |
| PDC-006 | USBPWR1 or host | GOFANCO | USB power | TBD |

Inventory: 5 Ethernet, 2 storage, 2 required + 1 optional video, 5 required + 1 optional AC, 6 low-voltage links. Logical links are not necessarily separate purchased cables; account for integral leads. Verify whether additional AC outlets or boundary links are needed.

## Per-link fields to resolve
Record exact source and destination ports, connectors, protocol, bandwidth, power voltage/current/polarity and PD or alternate mode as applicable, active/passive construction, permanence, route, bend radius, service slack, target length, purchased length, color, labels, evidence and verification state. For video verify display count, resolution, refresh, MST and whether any lead is integral. For SSDs verify maximum mutually supported interface rate. For AC verify local mains, PSU ratings, outlet spacing and simultaneous load.

## Layout and access
Keep each SSD near its host and SER5 near GOFANCO; avoid unnecessary video/Ethernet crossings. Locate switch for aggregate cable routing and accessible active and unused ports. Preserve airflow and manufacturer clearances. All external connectors on any face shall be accessible without displacing unrelated connectors or devices. Allow movement of the serviced cable and reusable retention. Determine boundary exits and service operations (connector access, tray extraction, device removal, rack movement). Length = routed distance + bend allowance + service slack; measure before buying.

## Identification
Canonical connection ID on both ends, with human-readable endpoint/port information. Develop and exercise color by function where available; never use color as sole identity or sacrifice specification. Switch port map remains TBD; a possible mapping is uplink 1, G11 2, SER5 3, J3011 4, PI2 5.

## Open decisions
Verify exact host/SSD ports and protocols, gofanco model and display path, Ethernet category and uplink, OEM PSU connectors and ratings, Pi and gofanco power sources, COTS PDU, port orientations, cable exits, service slack, lengths and colors. Custom centralized DC is deferred.

## P1 outputs
Preserve as-exercised and recommended go-forward connection records separately, including actual cable specs/lengths/colors, ports, labels, routing and service observations, problems and recommended changes. Feed physical layout, BOM, runbook and lessons learned.
