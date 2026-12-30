# Simulation and testing plan

## Target setup
- Siemens S7-1500, using a CPU 1516-3 PN/DP as the example target
- TIA Portal
- PLCSIM Advanced
- WinCC Advanced
- Simulated gateway / FMS endpoint

## Stage 1 — PLC interface simulation
Create PLC data blocks for command, status and diagnostics. Force or simulate:
- gateway heartbeat
- mission accepted / rejected
- robot assigned
- mission active / complete / failed
- robot at station
- transfer ready / transfer complete

## Stage 2 — handshake tests
| Test | Stimulus | Expected result |
|---|---|---|
| T01 | Valid mission request | Accepted once; matching mission ID returned |
| T02 | Duplicate request ID | No duplicate mission created |
| T03 | Invalid destination | Rejected with diagnostic |
| T04 | Gateway heartbeat lost | Communication unhealthy; new missions inhibited |
| T05 | Robot reports destination arrival | PLC waits for transfer-ready and station permissives |
| T06 | Transfer sensor timeout | Transfer sequence faults; no false completion |
| T07 | Mission failed | PLC exits active mission through defined fault path |
| T08 | Stale status | Status treated as invalid / unavailable |

## Stage 3 — integration tests
- Confirm message schema and protocol with the FMS supplier.
- Verify retry, timeout, reconnect and duplicate-message behaviour.
- Verify time synchronisation and event logs.
- Test power cycle and gateway restart recovery.
- Confirm that mission state is reconciled after communications return.

## Evidence
Record test ID, software version, initial conditions, stimulus, expected result, actual result, pass/fail, timestamp and defect reference.
