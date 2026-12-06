# switch-api

`switch-api` is a small, authenticated HTTP API for controlling devices through
configured ON and OFF sequences or a managed device controller. A logical switch can represent a printer,
amplifier, PC, light, or any other device without exposing its provider details
to API callers.

If you want to print documents on a printer through an HTTP API, see
[print-api](https://github.com/mu373/print-api).

## Features

- Named logical switches with independent ON and OFF sequences
- Serial execution of configured steps
- Per-switch operation locking to prevent overlapping actions
- SwitchBot Cloud API v1.1 support
- Optional Shelly Gen2+ local RPC support
- Managed IPP-printer power with separate supply and body states
- Delay steps between device actions
- API-key authentication, OpenAPI 3.0, and embedded Swagger UI
- Static Linux `amd64` builds with CGO disabled

## Supported step drivers

| Driver | Actions | Purpose |
| --- | --- | --- |
| `switchbot` | `turnOn`, `turnOff`, `press` | Send a SwitchBot Bot command. |
| `shelly-gen2` | `on`, `off`, `verify-on`, `verify-off` | Set the relay output or confirm its state through local RPC. |
| `delay` | — | Wait for a configured duration. |

An optional SwitchBot or Shelly step is reported as `skipped` only when its
provider or device is not configured. Once configured, a provider failure stops
the sequence and returns an error; it is never silently ignored.

## Managed IPP printers

Use a named printer controller instead of programming printer startup and cleanup
as YAML steps. See [the two-printer example](config.ipp-printers.example.yaml).

```yaml
switches:
  - id: office-printer
    driver: ipp-printer
    device_id: office
ipp_printers:
  office:
    ipp_uri: ipp://192.168.1.51:631/ipp/print
    supply: {driver: shelly-gen2, device_id: printer-plug}
    power_control:
      driver: switchbot
      device_id: REPLACE_WITH_SWITCHBOT_DEVICE_ID
    auto_start_wait: 30s
    startup_timeout: 60s
    shutdown_wait: 15s
    poll_interval: 1s
```

The controller owns startup, repeated ON protection, bounded shutdown grace, and
supply cleanup. YAML binds devices and timing values; `when_power` and
`continue_on_error` are not supported. Existing generic step sequences remain
fail-fast and are not allowed to bypass physical devices owned by a printer.

After restoring supply, ON waits up to `auto_start_wait` for automatic boot. A valid
read-only IPP response, including a printer fault, confirms body ON even at zero
watts. An already responsive body never receives another ON button action. Only
two OFF observations one poll apart authorize the body command. Positive or absent
meter readings without IPP response mean unknown, not OFF. A missing meter works
for automatically starting printers; omit `power_control` for plug-only devices.
The whole startup must fit `startup_timeout`, including any body command. IPP
power detection is not print readiness, job submission, or completion tracking.

OFF presses the body button only after two ON observations, waits up to
`shutdown_wait` (ending early after two OFF observations), then cuts and verifies
supply. Failed startup also cuts supply. Cleanup reserves ten seconds and can use
up to thirty seconds when the action deadline has time to spare. It runs independently
of caller cancellation. Hardware or network failure can still
prevent a confirmed cutoff. Original errors remain errors even after successful
cleanup. SwitchBot commands have a twenty-second budget and are never retried.
A network outage together with zero measured watts remains indistinguishable
from a stopped body; malformed or HTTP authentication-error responses instead fail.

Status and action responses expose `supply_state` and `device_state` separately;
legacy status remains an alias for supply state. Logical aliases referencing the
same printer share one lock; different printers have independent locks. Sharing
configured physical devices or the exact IPP endpoint across printer definitions
is rejected. Distinct DNS names for the same hardware cannot be detected: bind
each physical printer once and use logical aliases.

The controller depends on supply, body-control, and state-probe interfaces. Current
adapters are Shelly Gen2+, SwitchBot, and IPP. Other hardware requires a new adapter
and explicit configuration wiring, not changes to the printer lifecycle policy.

## Configuration

YAML is the standard configuration format. Unknown fields are rejected during
startup. JSON remains accepted for backward compatibility.

```bash
cp config.example.yaml config.yaml
cp .env.example .env
chmod 600 .env
```

Set the API key and SwitchBot credentials in `.env`.

```dotenv
# Used by clients calling switch-api.
SWITCH_CONTROL_API_KEY=replace-with-a-long-random-value

# Obtained from SwitchBot Developer Options.
SWITCHBOT_TOKEN=...
SWITCHBOT_SECRET=...

SWITCH_API_CONFIG=config.yaml
```

Each logical switch defines exactly which devices and actions are used. A
switch does not automatically use Shelly or SwitchBot. The following legacy step
examples are for manually sequenced devices; use the managed controller above for
printer startup and shutdown.

```yaml
switches:
  - id: amplifier
    display_name: Amplifier
    on:
      - driver: switchbot
        device_id: REPLACE_WITH_SWITCHBOT_DEVICE_ID
        action: turnOn
    off:
      - driver: switchbot
        device_id: REPLACE_WITH_SWITCHBOT_DEVICE_ID
        action: turnOff
```

### Add Shelly to one switch

Register only the Shelly devices that exist in your environment.

```yaml
shelly_devices:
  amplifier-plug:
    base_url: http://192.168.1.50
    component_id: 0

switches:
  - id: amplifier
    on:
      - driver: shelly-gen2
        device_id: amplifier-plug
        action: on
      - driver: shelly-gen2
        device_id: amplifier-plug
        action: verify-on
      - driver: delay
        duration: 2s
      - driver: switchbot
        device_id: REPLACE_WITH_SWITCHBOT_DEVICE_ID
        action: turnOn
    off:
      - driver: switchbot
        device_id: REPLACE_WITH_SWITCHBOT_DEVICE_ID
        action: turnOff
      - driver: delay
        duration: 15s
      - driver: shelly-gen2
        device_id: amplifier-plug
        action: off
      - driver: shelly-gen2
        device_id: amplifier-plug
        action: verify-off
```

`verify-on` and `verify-off` call `Switch.GetStatus` and require the configured
component's `output` to match the expected state. Verification makes up to three
attempts, waiting one second between failed attempts. A persistent mismatch, reported
device error, invalid response, or failed request stops the sequence after those
attempts. Cancellation or the action timeout ends retries immediately. Verification
does not change the relay state or retry commands. Its step result includes `output`
and, when the device provides it, `power_watts`. Relay output confirms electrical
supply; printer readiness is checked separately by the printing workflow.

The current Shelly driver targets unauthenticated Gen2+ RPC endpoints on a
trusted local network. Add Digest authentication support before using it with a
Shelly device that has HTTP authentication enabled.

## Run

```bash
set -a
source .env
set +a
./dist/switch-api
```

The default listen address is `:8010`. Set `listen_addr` in `config.yaml` to
use another address or port, for example `127.0.0.1:9010` for localhost only or
`:9010` for all interfaces. The service currently has no command-line address
or port flag.

Validate the selected configuration without credentials, listening, or device I/O:

```bash
SWITCH_API_CONFIG=config.yaml ./dist/switch-api -check-config
```

## API

All switch endpoints require `X-Api-Key` with `SWITCH_CONTROL_API_KEY`.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/healthz` | Unauthenticated process health check. |
| `GET` | `/switches` | List configured logical switches. |
| `GET` | `/switches/{id}/status` | Read configured Shelly relay states and power measurements. |
| `POST` | `/switches/{id}/on` | Execute the configured ON sequence. |
| `POST` | `/switches/{id}/off` | Execute the configured OFF sequence. |

```bash
curl \
  -H "X-Api-Key: $SWITCH_CONTROL_API_KEY" \
  -X POST \
  http://localhost:8010/switches/office-printer/on
```

The response contains an ordered result for every step.

```json
{
  "switch_id": "office-printer",
  "requested_state": "on",
  "status": "completed",
  "steps": [
    {
      "index": 0,
      "driver": "switchbot",
      "device_id": "...",
      "action": "turnOn",
      "status": "completed"
    }
  ]
}
```

The status endpoint reads each Shelly device referenced by the switch once,
without running ON/OFF steps. Its aggregate `status` is `on`, `off`, `mixed`, or
`unknown` when the switch has no configured Shelly devices. Provider faults and
unconfirmed states return an error rather than an inferred state. This endpoint
reports electrical supply, not the readiness of the connected appliance.

## OpenAPI and Swagger UI

When the service is running:

- OpenAPI document: `http://localhost:8010/openapi.yaml`
- Swagger UI: `http://localhost:8010/docs/`

Swagger UI assets are embedded in the binary and do not require browser access
to the public internet.

## Build and test

The Makefile pins Go `1.25.3`, Linux `amd64`, and `CGO_ENABLED=0` for release
builds.

```bash
make check
make test
make race
make build
make checksum
```

The release binary is written to `dist/switch-api`.

## systemd

An example unit is provided in `switch-api.service`.

```bash
sudo useradd --system --no-create-home switch-api
sudo mkdir -p /opt/switch-api
sudo cp dist/switch-api config.yaml /opt/switch-api/
sudo cp .env /opt/switch-api/.env
sudo chown -R switch-api:switch-api /opt/switch-api
sudo chmod 600 /opt/switch-api/.env /opt/switch-api/config.yaml
sudo cp switch-api.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now switch-api
```

## License

MIT License

### Printer timeout diagnostics

Shelly RPC attempts have a 3-second timeout within the existing operation deadline.
Read-only `Switch.GetStatus` calls retry transport failures up to 3 total attempts,
with 250 ms between attempts. If a printer relay write loses its acknowledgement,
the controller reads the relay output. A matching output confirms success. A
healthy relay reporting the opposite output permits one more explicit ON or OFF
command. An unreadable or faulty relay ends recovery with an error. SwitchBot
button commands are issued once.

Logs record RPC method, component, attempt, elapsed time, and whether the parent
operation expired. Printer logs include step outcomes, observations of supply/body
state, wait durations, and the final operation duration/state. Credentials and RPC
payloads are not logged. An OFF state after failure can be the result of cleanup;
use the preceding observations and failed step to identify the original failure.
