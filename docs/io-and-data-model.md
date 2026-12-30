# PLC interface and data model

This is a vendor-neutral starter tag model. Map it to the selected AMR supplier's supported interface before implementation.

## PLC-to-gateway command fields
| Field | Type | Meaning |
|---|---|---|
| `MissionRequest` | BOOL | Request a new mission |
| `MissionId` | STRING[32] | Unique request identifier |
| `SourceStation` | STRING[24] | Pickup location |
| `DestinationStation` | STRING[24] | Drop-off location |
| `LoadId` | STRING[32] | Optional tote / pallet / ULD reference |
| `CancelRequest` | BOOL | Request mission cancellation |
| `HeartbeatPLC` | BOOL / counter | PLC communication heartbeat |

## Gateway-to-PLC status fields
| Field | Type | Meaning |
|---|---|---|
| `CommHealthy` | BOOL | Gateway communication is healthy |
| `MissionAccepted` | BOOL | FMS accepted the mission |
| `MissionActive` | BOOL | Mission is in progress |
| `MissionComplete` | BOOL | Mission completed |
| `MissionFailed` | BOOL | Mission failed |
| `RobotId` | STRING[24] | Assigned robot |
| `RobotAtDestination` | BOOL | Robot reports arrival |
| `TransferReady` | BOOL | AMR is ready for station transfer |
| `FaultCode` | UINT | Interface / mission diagnostic code |
| `HeartbeatGateway` | BOOL / counter | Gateway heartbeat |

## State model
Suggested mission states:
- `0 Idle`
- `10 RequestPending`
- `20 Accepted`
- `30 EnRouteToPickup`
- `40 AtPickup`
- `50 EnRouteToDropoff`
- `60 AtDropoff`
- `70 Complete`
- `80 Failed`
- `90 Cancelled`

Use an enumerated type in the PLC where practical. Define state ownership clearly: the FMS owns robot navigation states; the PLC owns station sequence states.

## Interface rules
- PLC holds request data stable until acknowledged or rejected.
- Gateway returns an explicit result and echoes `MissionId`.
- A new mission must not overwrite an active mission unless cancellation / replacement is explicitly supported.
- Treat missing, invalid or stale status as unavailable.
- Define string encoding, maximum lengths, units, update rates and timeout values in the interface control document.
