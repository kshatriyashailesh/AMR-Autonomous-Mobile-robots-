# Open AMR Integration

An open-source reference project for integrating Autonomous Mobile Robots (AMRs) with industrial automation systems.

**Initial target platform:** Siemens S7-1500 / TIA Portal, with a simulated AMR interface and WinCC visualisation concepts.

> Project status: early-stage reference implementation. Examples are educational starting points, not a certified or production-ready AMR control or safety system.

## Goals
- Define a vendor-neutral AMR/PLC integration architecture.
- Demonstrate mission requests, robot status, fault handling and conveyor handshakes.
- Provide a simulation-first workflow for learning and testing.
- Document commissioning, diagnostics and safety boundaries.

## Repository map
- `docs/architecture.md` — system architecture and data flow
- `docs/io-and-data-model.md` — PLC interface and tag model
- `docs/sequence.md` — example mission and conveyor sequence
- `docs/simulation-and-testing.md` — simulation plan and test cases
- `docs/commissioning.md` — commissioning checklist
- `examples/amr_interface_example.json` — vendor-neutral example payload
- `examples/plc_scl/` — illustrative Siemens SCL snippets

## Suggested development environment
- TIA Portal with an S7-1500 CPU (target example: CPU 1516-3 PN/DP)
- PLCSIM Advanced for PLC-side simulation
- WinCC Advanced for operator visualisation
- A simulated AMR endpoint or vendor fleet manager

The examples do not require a physical AMR to begin learning.

## Safety notice
AMR navigation, protective fields, emergency stops, personnel detection and safety-rated functions must remain within the robot manufacturer's certified safety architecture and the site's risk-assessed safety system. Standard PLC logic and this repository must not replace safety-rated controls. Validate all interfaces with the AMR supplier and site safety team.

## Roadmap
1. Architecture and interface definition
2. PLC data blocks and handshake example
3. Simulated AMR endpoint
4. WinCC diagnostics concept
5. Test harness and fault-injection scenarios
6. Vendor-specific adapters (only where documented)

## Contributing
Issues, corrections, vendor-neutral examples and documentation improvements are welcome. See `CONTRIBUTING.md`.

## License
MIT. See `LICENSE`.
