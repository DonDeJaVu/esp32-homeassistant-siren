# ESP32 Home Assistant Siren

A DIY 12 V siren with an integrated strobe light, controlled by an ESP32-C3 and integrated with Home Assistant, ESPHome and Alarmo.

> **Project status:** This repository documents a personal working setup. The ESPHome configuration and GPIO assignment reflect the documented build. The wiring information is a functional concept, not a verified component-level circuit. Check the exact board, driver module and siren specifications before reproducing the project.

## What it does

- Controls a 12 V siren with an integrated strobe light through an external driver stage.
- Uses an ESP32-C3 running ESPHome.
- Integrates with the Alarmo alarm panel in Home Assistant.
- Turns the siren on when Alarmo enters the `triggered` state.
- Turns the siren off after a maximum of 60 seconds, or earlier when Alarmo is disarmed.
- Starts with the ESPHome GPIO output switched off after a restart.

## Hardware

- ESP32-C3 development board
- 12 V siren with integrated strobe light
- Suitable MOSFET or relay driver stage for the siren load
- 12 V DC power supply (the documented setup uses either a 1 A or 1.5 A supply)
- DC/DC step-down converter to power the ESP32 from the 12 V supply
- Suitable wiring, connectors and overcurrent protection

**Important:** Never connect the 12 V siren directly to an ESP32 GPIO. Use a correctly rated driver stage. Verify the siren's current draw, the driver topology and the power supply capacity before connecting the load.

## Software

- Home Assistant
- ESPHome
- Alarmo integration

The example configuration refers to these entity IDs:

| Entity | Example ID |
|---|---|
| Alarmo panel | `alarm_control_panel.alarmo` |
| ESPHome siren switch | `switch.flur_sirene_one_sirene` |

These IDs are installation-specific. Replace them with the entity IDs used in your Home Assistant instance.

## GPIO assignment

| Function | ESP32-C3 GPIO |
|---|---:|
| External siren driver control | GPIO4 |

The GPIO is a control signal only. It must not carry the siren's load current.

## Repository contents

| Path | Description |
|---|---|
| [`esphome/sirene-one.yaml`](esphome/sirene-one.yaml) | ESPHome firmware template |
| [`esphome/secrets.yaml.example`](esphome/secrets.yaml.example) | Example secrets file with placeholders |
| [`docs/wiring.md`](docs/wiring.md) | Power concept, GPIO assignment and electrical safety notes |
| [`docs/installation.md`](docs/installation.md) | Setup, flashing and commissioning |
| [`docs/troubleshooting.md`](docs/troubleshooting.md) | Troubleshooting and safety checklist |
| [`automations/alarmo-sirene-60-sekunden.yaml`](automations/alarmo-sirene-60-sekunden.yaml) | Home Assistant automation with a 60-second maximum run time |

## Getting started

1. Read [the wiring guide](docs/wiring.md) and verify the actual hardware and power requirements.
2. Install ESPHome Device Builder in Home Assistant.
3. Copy [the firmware template](esphome/sirene-one.yaml) into a new ESPHome device configuration.
4. Copy the placeholders from [`secrets.yaml.example`](esphome/secrets.yaml.example) into a local `secrets.yaml` file and enter your own credentials.
5. Validate and compile the YAML, then flash the ESP32-C3.
6. Confirm that the ESPHome device is online in Home Assistant.
7. Import [the Alarmo automation](automations/alarmo-sirene-60-sekunden.yaml) and replace the example entity IDs if necessary.
8. Test the automation without connecting the siren load first. Then test the complete system in a controlled and safe state.

See [docs/installation.md](docs/installation.md) for the full procedure.

## Alarm behaviour

The automation starts the siren when the configured Alarmo entity changes to `triggered`. It waits until Alarmo becomes `disarmed`, or until the 60-second timeout expires, and then switches the siren off.

The automation is separate from the ESPHome firmware. Verify the entity IDs and test the behaviour in your own Home Assistant installation before relying on it.

## Security and privacy

- Never commit Wi-Fi credentials, API encryption keys, fallback access point passwords, OTA passwords or private hostnames.
- The example secrets file contains placeholders only.
- Keep your configured `secrets.yaml` outside version control.
- If credentials have ever been exposed, rotate them. Removing a value from the latest file does not erase it from earlier Git commits.
- Do not expose the siren controller or Home Assistant to the public internet without appropriate security controls.

## Known limitations and open items

- The exact siren model and its current draw have not yet been documented.
- The exact driver module and whether it switches the positive or negative supply line must be verified.
- The wiring diagram is a functional overview, not a verified point-to-point wiring plan.
- A component-specific bill of materials and photographs of the actual build have not yet been added.

## License

No license has been specified for this repository yet.
