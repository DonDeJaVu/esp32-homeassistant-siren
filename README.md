# ESP32 Home Assistant Siren

A DIY 12 V siren with an integrated strobe light, controlled by an ESP32-C3 and integrated with Home Assistant, ESPHome and Alarmo.

> **Project status:** This repository documents a personally built and tested setup. The listed components are installed and working together in the documented build. The wiring information is a functional overview; check the exact board pinout and module terminals before reproducing the project.

## What it does

- Controls a 12 V siren with an integrated strobe light through an external MOSFET driver module.
- Uses an ESP32-C3 running ESPHome.
- Integrates with the Alarmo alarm panel in Home Assistant.
- Turns the siren on when Alarmo enters the `triggered` state.
- Turns the siren off after a maximum of 60 seconds, or earlier when Alarmo is disarmed.
- Starts with the ESPHome GPIO output switched off after a restart.

## Hardware

| Component | Model / specification | Purpose |
|---|---|---|
| Microcontroller | GERUI ESP32-C3 development board, 4 MB flash | ESPHome controller |
| Alarm device | BAIFULAI DC 12 V mini sound-and-light alarm, 1 W, 120 dB, IP54 | Combined siren and strobe |
| Load driver | GERUI RF-520 / IRF520 MOSFET driver module | Switches the 12 V alarm load |
| Voltage converter | MP1584EN adjustable DC/DC buck converter, 4.5–28 V input, 0.8–20 V output | Steps 12 V down to the ESP32 supply voltage |
| Power supply | 12 V DC, 1.5 A | Supplies the alarm and converter |

The product descriptions and ratings above are transcribed from the supplied product screenshots. The MP1584EN output must be adjusted and measured before it is connected to the ESP32. Set it to the input voltage required by the selected ESP32-C3 board (the documented concept uses 5 V at the board's 5 V input).

**Important:** Never connect the 12 V siren directly to an ESP32 GPIO. GPIO4 is a control signal only; it must not carry the siren's load current. All listed components are reported to work correctly together in this build. The RF-520 module is advertised for 3.3 V / 5 V control; its suitability should still be checked if the project is reproduced with a different module revision or load.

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
| RF-520 driver control | GPIO4 |

The GPIO is a control signal only. It must not carry the siren's load current.

## Repository contents

| Path | Description |
|---|---|
| [`esphome/sirene-one.yaml`](esphome/sirene-one.yaml) | ESPHome firmware template |
| [`esphome/secrets.yaml.example`](esphome/secrets.yaml.example) | Example secrets file with placeholders |
| [`docs/wiring.md`](docs/wiring.md) | Power concept, component details, GPIO assignment and electrical safety notes |
| [`docs/installation.md`](docs/installation.md) | Setup, flashing and commissioning |
| [`docs/troubleshooting.md`](docs/troubleshooting.md) | Troubleshooting and safety checklist |
| [`automations/alarmo-siren-60-seconds.yaml`](automations/alarmo-siren-60-seconds.yaml) | Home Assistant automation with a 60-second maximum run time |

## Getting started

1. Read [the wiring guide](docs/wiring.md) and verify the actual hardware and power requirements.
2. Install ESPHome Device Builder in Home Assistant.
3. Copy [the firmware template](esphome/sirene-one.yaml) into a new ESPHome device configuration.
4. Copy the placeholders from [`secrets.yaml.example`](esphome/secrets.yaml.example) into a local `secrets.yaml` file and enter your own credentials.
5. Adjust and measure the MP1584EN output before connecting the ESP32.
6. Validate and compile the YAML, then flash the ESP32-C3.
7. Confirm that the ESPHome device is online in Home Assistant.
8. Import [the Alarmo automation](automations/alarmo-siren-60-seconds.yaml) and replace the example entity IDs if necessary.
9. Test the automation without connecting the siren load first. Then test the complete system in a controlled and safe state.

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

- The exact terminal layout and switching topology of the RF-520 module have not been independently documented.
- The siren's 1 W product rating is known, but its measured operating and startup current have not been recorded.
- The actual MP1584EN output setting should be measured and documented.
- The wiring diagram is a functional overview, not a verified point-to-point wiring plan.
- Photos of the completed wiring and enclosure have not yet been added.

## License

This project is released under the [MIT License](LICENSE).
