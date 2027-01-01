# ESP32 reverse osmosis flow and volume monitor

ESPHome firmware that measures the water going into and out of a reverse osmosis (RO) filter, and works out how much is sent to the drain. Readings go to Home Assistant over Wi-Fi.

It uses one or two hall effect flow sensors. Each sensor is optional:

| Installed | What you get |
|---|---|
| Inlet and outlet | Inlet, outlet, and flush (waste) water |
| Inlet only | Inlet water |
| Outlet only | Filtered water |

Flush water is calculated as inlet minus outlet. It was built on a tankless RO system. With a storage tank the inlet and outlet run at different times, so the flush total can still be useful but the live flush flow rate is not.

## Hardware

- An ESP32 dev board (`esp32dev`)
- One or two Digiten FL-308 flow sensors, or similar pulse-output sensors

| Sensor wire | Inlet sensor | Outlet sensor |
|---|---|---|
| Red | 5V / VIN | 5V / VIN |
| Black | GND | GND |
| Yellow (signal) | GPIO27 | GPIO26 |

ESP32 inputs are 3.3V. Measure the yellow wire before you connect it. If it reaches 5V, use a voltage divider (10k from the signal to the GPIO, 20k from the GPIO to GND).

## Install

1. Install [ESPHome](https://esphome.io/).
2. Copy `secrets.example.yaml` to `secrets.yaml` and fill in your own values.
3. In `sink-water-meter.yaml`, edit `packages:` to match your sensors. The notes at the top of the file explain each setup.
4. Connect the ESP32 by USB and flash it:

   ```bash
   esphome run sink-water-meter.yaml
   ```

5. Connect the board to your Wi-Fi (see below).
6. In Home Assistant, go to Settings > Devices & services and add the discovered device. Use the `api_key` from `secrets.yaml`.

Later updates can go over Wi-Fi with the same command, and keep the saved network. Don't reset the board for about a minute after an update, or it may roll back to the previous firmware.

### Wi-Fi setup

Used for a new board and after a Wi-Fi reset:

1. On a phone or computer, join the hotspot **Water Meter Fallback**. It has no password.
2. The setup page should open by itself. If not, go to `http://192.168.4.1`.
3. Choose your network and enter its password.

The hotspot only appears on a new board or after a Wi-Fi reset. If your Wi-Fi goes down, the board keeps counting and keeps trying to reconnect.

To reset Wi-Fi, hold the board's BOOT button for 10 seconds, then let go. The board forgets its network and restarts with the hotspot. Totals and calibration are kept. The reset has not been tested on a real board yet.

## Calibrate

Calibrate before trusting the numbers. The starting value is only a guess, and two sensors of the same model read very differently in this build (about 3,776 and 8,816 pulses per gallon).

**Outlet**

1. Set **Outlet Calibration Amount** to the size of your container.
2. Turn on **Outlet Calibrate**.
3. Fill the container from the faucet, then turn the switch off.

**Outlet Calibration Status** shows the result. Turning the switch off with almost no water run cancels without saving, and it times out after 10 minutes with no flow.

**Inlet**

Water measured at the faucet is not the same as water entering the filter, because some goes down the drain. To account for it:

1. Put the filter's drain line in a container.
2. Turn on **Inlet Calibrate**, fill a known amount at the faucet, and turn it off.
3. Note the pulse count in **Inlet Calibration Status**, and measure the drain water.
4. Divide the pulses by the total gallons (faucet plus drain), and enter that in **Inlet Pulses per Gallon**.

## Entities

Each installed sensor has:

- **Flow Rate**: pulses counted over the last 2 seconds, sent at most every 500 ms
- **Water Used**: running total, which works with the Energy dashboard
- **Current Use** and **Last Use**: water for the use in progress and the one before it
- **Calibrate**, **Calibration Amount**, **Pulses per Gallon**, **Calibration Status**, and **Reset Water Total**

Flush has the same flow, total, and use readings, plus its own reset.

A use starts when the outlet starts flowing, and ends after **Use End Delay** seconds without outlet flow (10 by default). Inlet-only setups need `triggers_use: "true"` on the inlet.

Totals and calibration are saved on the board and are meant to survive reboots and firmware updates. One update during development did reset the totals, and the cause wasn't found, so note them before you update. A sudden power cut can lose up to the last 5 minutes.

## Files

- `sink-water-meter.yaml`: main config, and where you choose sensors
- `flow-sensor.yaml`: one flow sensor, used once for the inlet and once for the outlet
- `flush.yaml`: inlet minus outlet
