# Wiring and GPIO assignment

## Known project hardware

- Controller: ESP32-C3
- ESPHome control output: GPIO4
- Alarm device: 12 V siren with an integrated strobe light
- Home Assistant / Alarmo controls the ESPHome switch
- Power supply: 12 V DC, either 1 A or 1.5 A in the documented setup
- A DC/DC step-down converter powers the ESP32 from the same 12 V supply

The siren and strobe are integrated into one device and are therefore documented as a single 12 V load controlled by one output.

## Power supply concept

The 12 V power supply feeds two parallel branches:

1. The 12 V siren through a suitable load driver.
2. The step-down converter, which provides the supply voltage for the ESP32.

A 12 V / 1 A power supply can theoretically deliver up to 12 W; a 12 V / 1.5 A supply can deliver up to 18 W. These are the total maximum output powers. The siren and ESP32 branch must remain within the power supply's rated capacity. Startup current and sufficient headroom must also be considered.

Without the siren's datasheet or a current measurement, it is not possible to confirm whether the existing power supply is sufficient.

## Functional diagram

The diagram below shows the documented power concept. The exact driver circuit and its terminal assignments must be checked against the hardware actually used.

```text
                       12 V power supply
                         +12 V / GND
                              |
                   +----------+-----------+
                   |                      |
                   |                      |
             12 V siren             DC/DC step-down
             (+)      (-)             IN+       IN-
              |        |               |         |
            +12 V   Load output       +12 V     GND
                       |                |
                  MOSFET / relay        |  OUT+ / OUT-
                       |                |       |
                      GND            ESP32-C3 5 V/GND
                                       |
                                     GPIO4
                                       |
                              Driver control input
```

For a non-isolated MOSFET driver, ESP32 GND, step-down GND and 12 V supply negative must be connected as required by the actual circuit. For isolated modules, follow the module manufacturer's wiring instructions.

**Important:** This is a functional diagram, not a component-specific wiring plan. Do not use it as an unverified point-to-point wiring instruction. In particular, determine whether the driver switches the positive or negative supply line and whether it is rated for the siren's load current.

## Electrical safety and sizing

- Never connect GPIO4 directly to 12 V or to the siren load current.
- Select a driver stage rated for the siren's operating and startup current.
- For a MOSFET circuit, use a logic-level MOSFET specified for a 3.3 V gate drive and an appropriate gate circuit.
- Protect the 12 V supply branch with a correctly rated fuse.
- Check the siren's polarity and terminal assignment against its datasheet.
- Do not add protection components to electronic sirens or strobe lights indiscriminately; follow the manufacturer's instructions and the actual circuit topology.
- The step-down converter input must tolerate 12 V. Its output must match the ESP32 board's supported supply input. Measure the output voltage before connecting the ESP32.
- Do not operate the power supply continuously at its maximum rating.
- Select wire gauges appropriate for the current and cable length.

## Information still needed for a final wiring diagram

1. Manufacturer, model or a photo of the 12 V siren's rating label
2. Siren current draw in amperes (A) or power rating in watts (W)
3. Photo/model of the MOSFET or relay board and its terminals
4. Step-down converter model and configured output voltage

A reliable component-level wiring diagram can only be produced once these details are known.
