# Reference architecture

## Scope
This document describes a conceptual integration boundary between a warehouse/parcel automation PLC and an AMR fleet-management system (FMS). The FMS remains responsible for robot navigation, localisation, route planning and fleet-level traffic coordination.

## Logical components

```mermaid
flowchart LR
    HMI[WinCC Advanced HMI] <--> PLC[Siemens S7-1500]
    PLC <--> GW[AMR Integration Gateway]
    GW <--> FMS[AMR Fleet Manager]
    FMS <--> R1[AMR 01]
    FMS <--> R2[AMR 02]
    PLC <--> CV[Conveyor / Transfer Station]
    PLC <--> SAFETY[Safety System]
```

## Responsibilities
| Component | Responsibility |
|---|---|
| S7-1500 PLC | Station sequence, permissives, request/acknowledge handshakes, conveyor control, diagnostics |
| Integration gateway | Protocol translation, validation, retry handling, message correlation and logging |
| Fleet manager | Mission allocation, robot selection, navigation, traffic management and robot health |
| WinCC Advanced | Operator commands, status, alarms and diagnostics |
| Safety system | Certified safety functions, emergency stops and protective devices |

## Recommended interface principles
1. Use explicit request/acknowledge states; avoid relying on a single pulse that can be missed.
2. Include a mission ID or sequence counter to correlate commands and responses.
3. Distinguish communication health from robot availability and mission state.
4. Apply timeouts, stale-data detection and defined recovery behaviour.
5. Make commands idempotent where possible, so retries do not create duplicate missions.
6. Keep safety functions independent of non-safety AMR telemetry and ordinary Ethernet messaging.

## Typical mission flow
1. PLC confirms station is ready and the transfer zone is clear.
2. PLC requests a transport mission with source, destination and load reference.
3. Gateway validates and forwards the mission to the FMS.
4. FMS acknowledges acceptance and assigns a robot.
5. FMS publishes mission and robot status.
6. At the destination, station PLC and AMR exchange arrival / transfer-ready states.
7. PLC runs the conveyor transfer sequence.
8. PLC confirms transfer complete; FMS closes the mission.

## Network and cybersecurity
Place the gateway in a controlled industrial network zone. Permit only required source/destination pairs and ports. Use authenticated and encrypted communication where supported, managed credentials, least privilege, time synchronisation, logging, backups and change control. Do not expose PLCs or the FMS directly to the public internet.
