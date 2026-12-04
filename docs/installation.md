# Installation

## Requirements

- Home Assistant with the Alarmo integration configured
- ESPHome Device Builder
- ESP32-C3 development board
- 12 V siren with integrated strobe light
- Suitable driver stage for the siren load
- 12 V DC power supply and a suitable step-down converter for the ESP32
- Network connection between Home Assistant and the ESP32

## 1. Verify the hardware

Read [wiring.md](wiring.md) before connecting the hardware.

Verify the ESP32-C3 board pinout, the siren's polarity and current draw, the driver board's switching topology, and the step-down converter's output voltage. The wiring diagram is a functional overview and must not be treated as a verified point-to-point wiring plan.

## 2. Create the ESPHome device

1. Open ESPHome Device Builder in Home Assistant.
2. Create a device named `sirene-one`, or use an existing ESPHome device.
3. Open the device's YAML editor.
4. Use [sirene-one.yaml](../esphome/sirene-one.yaml) as the configuration template.

## 3. Configure credentials locally

Copy the values from [secrets.yaml.example](../esphome/secrets.yaml.example) into a local `secrets.yaml` file and replace every placeholder:

- Wi-Fi SSID and password
- Fallback access point password
- API encryption key

Never commit your real `secrets.yaml` file.

## 4. Compile and flash

1. Validate the YAML configuration in ESPHome.
2. Compile the firmware.
3. Flash the ESP32-C3 over USB for the initial installation.
4. Confirm that the device connects to Wi-Fi.
5. Confirm that the ESPHome integration shows the device as online in Home Assistant.

## 5. Configure the Alarmo automation

1. Open the Home Assistant automation editor.
2. Import or recreate the automation in [alarmo-sirene-60-sekunden.yaml](../automations/alarmo-sirene-60-sekunden.yaml).
3. Verify the Alarmo entity ID and the ESPHome siren switch entity ID.
4. Save the automation and check that it is enabled.

## 6. Test safely

1. Test the ESPHome switch without the 12 V siren connected.
2. Verify that GPIO4 switches the driver input as expected.
3. Test the automation with Alarmo in a safe test state.
4. Confirm that the siren turns off when Alarmo is disarmed.
5. Confirm that the siren turns off after the 60-second timeout.
6. Only then test the complete hardware under controlled conditions.

Keep another way to disarm Alarmo available during testing.
