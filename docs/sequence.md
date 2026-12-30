# Example PLC sequence

## Mission request
1. Confirm automatic mode, station healthy, no active mission and destination valid.
2. Confirm transfer equipment is in its safe non-transfer state.
3. Write mission ID, source, destination and load ID.
4. Set `MissionRequest` and hold it until gateway acknowledgement.
5. On accepted response with matching mission ID, clear request and enter `MissionActive`.
6. Monitor mission state, heartbeat and timeout.
7. On `RobotAtDestination` and `TransferReady`, start the station transfer handshake.
8. Confirm load transfer using station sensors and sequence feedback.
9. Set transfer complete acknowledgement.
10. Close mission and return to idle.

## Conveyor transfer handshake (conceptual)
| PLC / station | AMR / FMS | Expected behaviour |
|---|---|---|
| `StationReady` | — | PLC confirms station can receive / dispatch |
| — | `RobotAtStation` | Robot reports docked at station |
| — | `TransferReady` | AMR confirms transfer interface ready |
| `TransferStart` | — | PLC starts conveyor only after all permissives |
| `TransferRunning` | — | Transfer in progress |
| `TransferComplete` | — | PLC confirms load transfer |
| — | `TransferAcknowledged` | AMR/FMS acknowledges handover |

## Fault handling
- Communication loss: inhibit new mission requests; apply a defined station stop / hold strategy.
- Mission rejection: show reason and require operator or sequence-level recovery.
- Mission timeout: stop progressing the sequence and raise a diagnostic.
- Robot unavailable: wait or request another robot only if the FMS contract supports reassignment.
- Sensor disagreement: stop transfer and require a defined recovery procedure.

Never use ordinary AMR status bits as a substitute for safety-rated protective functions.
