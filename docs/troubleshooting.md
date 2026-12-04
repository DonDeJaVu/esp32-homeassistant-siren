# Troubleshooting and safety

## ESP32 is offline

- Check the Wi-Fi credentials in the local `secrets.yaml`.
- Confirm that the ESP32 and Home Assistant can communicate over the network.
- Review the ESPHome device logs.
- Check the power supply and step-down converter output.

## The siren does not switch on

- Confirm that the ESPHome device is online.
- Check that the configured GPIO4 output changes state.
- Verify the Alarmo entity ID in the automation.
- Verify the ESPHome switch entity ID in the automation.
- Check the driver board's input requirements and wiring.
- Confirm that the 12 V supply can provide the required current.

## The siren does not switch off

- Confirm that the automation is enabled.
- Check the automation trace in Home Assistant.
- Verify that the configured Alarmo entity reaches the `disarmed` state.
- Confirm that the 60-second timeout is present in the automation.
- Test the ESPHome switch manually.

## The ESP32 reboots when the siren starts

- Check whether the 12 V power supply is overloaded.
- Measure the 12 V rail while the siren is active.
- Check the step-down converter's output under load.
- Check wiring, connectors, grounding and voltage drop.
- Consider the siren's startup current, not only its nominal current.

## Electrical safety checklist

- Never connect the siren directly to an ESP32 GPIO.
- Verify the driver board's voltage and current ratings.
- Confirm the correct switching topology before wiring the load.
- Use appropriate overcurrent protection.
- Measure the step-down output before connecting the ESP32.
- Disconnect power before changing wiring.
- Do not rely on the generic functional diagram as a final wiring plan.

## Project limitations

This repository does not yet identify the exact siren model, driver board or step-down converter. The final circuit must be checked against the actual components before the project is reproduced or used in a safety-critical environment.
