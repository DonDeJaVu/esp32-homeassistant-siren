# Wiring and GPIO assignment

## Components used

The following hardware is based on the product screenshots supplied for this project. The user confirms that all listed components are installed and working correctly together in the actual build.

| Component | Product shown | Relevant details |
|---|---|---|
| Controller | GERUI ESP32-C3 development board | ESP32-C3, 4 MB flash |
| Alarm device | BAIFULAI mini sound-and-light alarm | DC 12 V, 1 W, 120 dB, IP54; integrated sounder and strobe |
| MOSFET driver | GERUI RF-520 / IRF520 module | Product listing states 0–24 V load range and 3.3 V / 5 V control |
| Step-down converter | MP1588EN adjustable buck module | Input 4.5–28 V; adjustable output 0.8–20 V |
| Power supply | 12 V DC, 1.5 A | Supplies the alarm and step-down converter |

The siren and strobe are integrated into one device and are documented as a single 12 V load controlled by one output.

## Known control and power details

- ESPHome control output: GPIO4
- Alarm device supply: 12 V DC
- Power supply: 12 V, 1.5 A (18 W nominal maximum output)
- The MP1584EN converter reduces the 12 V supply to the voltage required by the ESP32-C3 board.
- The MP1584EN output is adjustable. Measure it with a multimeter and set it to the correct board input voltage before connecting the ESP32. The documented concept uses 5 V at the board's 5 V input.

## Functional power concept

The 12 V power supply feeds two branches:

1. The 12 V alarm device through the RF-520 MOSFET driver module.
2. The MP1584EN step-down converter, which supplies the ESP32-C3.

```text
                       12 V DC / 1.5 A power supply
                         +12 V / GND
                              |
                   +----------+-----------+
                   |                      |
                   |                      |
             RF-520 driver          MP1584EN buck
                   |                 IN+       IN-
              12 V alarm                |         |
             (sound + strobe)         +12 V     GND
                                       |
                                  OUT+ / OUT-
                                       |
                                  ESP32-C3 board
                                    5 V / GND
                                       |
                                    GPIO4
                                       |
                              RF-520 control input
```

This is a functional overview only. It does not specify the RF-520 terminal-to-terminal wiring. Check the markings and documentation for the exact module revision before making connections. Confirm whether the module switches the positive or negative side of the load and connect the grounds as required by its circuit.

## Notes about the working RF-520 setup

The product listing describes the module as an RF-520 / IRF520 driver and advertises 3.3 V / 5 V control. The user confirms that the module works correctly with the ESP32-C3 and the alarm in this particular build.

The IRF520 is not generally considered a logic-level MOSFET for guaranteed low-resistance operation from a 3.3 V gate signal. The successful operation of this specific setup is recorded as a project observation; it should not be taken as a guarantee for other module revisions, loads or wiring arrangements.

## Electrical safety and sizing

- Never connect GPIO4 directly to 12 V or to the alarm load current.
- The alarm is listed as 1 W, but its actual operating and startup current has not been measured.
- The 12 V / 1.5 A supply has a nominal maximum output of 18 W. Keep the combined load within its rating and allow suitable headroom.
- Protect the 12 V branch with an appropriately rated fuse.
- Check the alarm's polarity and the driver module's terminal assignment before powering the circuit.
- Adjust and measure the MP1584EN output before connecting the ESP32-C3. Do not rely on the converter's factory setting.
- Use the ESP32 board's documented power input; do not feed 5 V into a 3.3 V pin.
- Select wire gauges appropriate for the current and cable length.
- Do not operate the power supply continuously at its maximum rating.

## Details that could still be documented

1. The MP1584EN output voltage as measured on the finished build.
2. Which RF-520 terminals are used for the supply, alarm and GPIO control.
3. Whether the RF-520 switches the positive or negative side.
4. The alarm's measured current when sounding and flashing.

A final point-to-point wiring diagram should be based on clear photos of the actual connected modules and their terminal labels.
