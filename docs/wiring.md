# Wiring and GPIO assignment

## Components used

The following hardware is based on the product screenshots supplied for this project.

| Component | Product shown | Relevant details |
|---|---|---|
| Controller | GERUI ESP32-C3 development board | ESP32-C3, 4 MB flash |
| Alarm device | BAIFULAI mini sound-and-light alarm | DC 12 V, 1 W, 120 dB, IP54; integrated sounder and strobe |
| MOSFET driver | GERUI RF-520 / IRF520 module | Product listing states 0–24 V load range and 3.3 V / 5 V control |
| Step-down converter | MP1584EN adjustable buck module | Input 4.5–28 V; adjustable output 0.8–20 V |

The siren and strobe are integrated into one device and are documented as a single 12 V load controlled by one output.

## Known control and power details

- ESPHome control output: GPIO4
- Alarm device supply: 12 V DC
- Power supply in the documented setup: 12 V, either 1 A or 1.5 A
- The MP1584EN converter reduces the 12 V supply to the voltage required by the ESP32-C3 board.
- The MP1584EN output is adjustable. Measure it with a multimeter and set it to the correct board input voltage before connecting the ESP32. The documented concept uses 5 V at the board's 5 V input.

## Functional power concept

The 12 V power supply feeds two branches:

1. The 12 V alarm device through the RF-520 MOSFET driver module.
2. The MP1584EN step-down converter, which supplies the ESP32-C3.

```text
                       12 V DC power supply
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

## Important notes about the RF-520

The product listing describes the module as an RF-520 / IRF520 driver and advertises 3.3 V / 5 V control. However, the IRF520 is not generally considered a logic-level MOSFET for guaranteed low-resistance operation from a 3.3 V gate signal.

For this ESP32-C3 project:

- Verify that the alarm switches reliably from the actual GPIO4 signal.
- Check the MOSFET module for excessive heating during a sustained test.
- Do not assume the listing's 3.3 V wording guarantees suitability at the actual load current.
- If switching is unreliable or the module becomes hot, use a properly specified logic-level driver compatible with a 3.3 V control signal.

## Electrical safety and sizing

- Never connect GPIO4 directly to 12 V or to the alarm load current.
- The alarm is listed as 1 W, but record its actual operating and startup current if possible.
- Confirm that the 12 V supply has sufficient capacity for both branches and startup conditions.
- Protect the 12 V branch with an appropriately rated fuse.
- Check the alarm's polarity and the driver module's terminal assignment before powering the circuit.
- Adjust and measure the MP1584EN output before connecting the ESP32-C3. Do not rely on the converter's factory setting.
- Use the ESP32 board's documented power input; do not feed 5 V into a 3.3 V pin.
- Select wire gauges appropriate for the current and cable length.
- Do not operate the power supply continuously at its maximum rating.

## Details to confirm on the finished build

1. Which 12 V power supply (1 A or 1.5 A) is installed?
2. What output voltage is set on the MP1584EN?
3. Which RF-520 terminals are used for the supply, alarm and GPIO control?
4. Is the RF-520 module switching the positive or negative side?
5. What current does the alarm draw when sounding and flashing?

A final point-to-point wiring diagram should be based on clear photos of the actual connected modules and their terminal labels.
