# TODO

Open items for this example at v1.5.0 (CAS BACnet Stack `6.x` @ `343774c8d`, 6.3.0).

## Known defects

None. Every check of what a B-SA is for, and of how it fails, passes (`tests/`,
see [tests/README.md](tests/README.md)).

## By design, not planned

A B-SA (ANSI/ASHRAE 135-2024 Annex L.4.4) is a simple device, so this example
deliberately does not implement:

- ReadPropertyMultiple, WritePropertyMultiple, SubscribeCOV (DS-RPM-B, DS-WPM-B,
  DS-COV-B): a client reads and writes one property at a time.
- DeviceCommunicationControl, TimeSynchronization and ReinitializeDevice.
- Alarming and event reporting, scheduling and trending.

## Test-only hook

The disconnected valve is driven by the environment variable
`CAS_EXAMPLE_TEST_ACTUATOR_FAULT_FILE`; nothing on the network can disconnect the
simulated valve. When you port the example to hardware, set `Reliability` from your
output driver's own diagnostics (see README "The actuator simulation").
