# ESPHome VOC meter

A small air quality meter: VOC index, NOx index, temperature and humidity on an OLED screen and in Home Assistant. It also works on its own, without Wi-Fi.

![VOC meter](voc-meter.jpg)

## Parts

- ESP32-C3 SuperMini
- SGP41 (VOC and NOx), I²C address `0x59`
- SHT4x, for example SHT40 (temperature and humidity), address `0x44`
- 0.96" 128×64 I²C OLED with an SSD1306 controller, address `0x3C`

## Enclosure

3D models of the case: [MakerWorld](https://makerworld.com/en/models/3965821), [Printables](https://www.printables.com/model/1988118-air-monitor-esp32-voc-nox-sensor-for-home-assistan).

## Wiring

All three modules share the same four wires:

| Module | ESP32-C3 |
|---|---|
| VCC | 3V3 |
| GND | GND |
| SDA | GPIO4 |
| SCL | GPIO3 |

## Flashing

You need Python 3.12 or newer and a USB-C data cable. Tested with ESPHome 2026.12.2.

1. Install ESPHome in a virtual environment (on Windows, activate it with `.venv\Scripts\activate`):

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install esphome==2026.12.2
   ```

2. Copy `secrets.example.yaml` to `secrets.yaml` and set your own password in it. It protects the device's setup access point; it is not your home Wi-Fi password.

3. Plug the board in and run:

   ```bash
   esphome run voc-meter.yaml
   ```

   Pick the USB port when asked. The first build downloads the toolchain and can take a while.

If the port does not show up, hold BOOT while plugging the board in, then try again.

When it is done, the log should list `0x3C`, `0x44` and `0x59` under "Results from bus scan". If one is missing, check that module's wiring.

## Wi-Fi and Home Assistant

1. Join the **VOC Meter** network from a phone, using the password from `secrets.yaml`.
2. Choose your 2.4 GHz network on the page that opens. If it does not open, go to `http://192.168.4.1`.
3. In Home Assistant, open **Settings → Devices & services** and add the discovered device. Do this right away: Home Assistant sets the encryption key on the first connection, and until then anyone on your network could do it.

If the saved network is unavailable, the access point should come back after about a minute and a half, so you can choose another one.

## Reading the values

VOC and NOx are Sensirion indices from 1 to 500, not concentrations. They compare the air with what the sensor has recently seen: 100 is the usual level for VOC, 1 for NOx. Higher means more than usual.

They appear about 100 seconds after power-on; until then the bar shows warm-up progress, and afterwards the VOC index on its 1–500 scale. The indices take several hours to settle in a new place.

The icon in the corner shows the Wi-Fi signal, or a cross when there is no connection. The picture moves by one pixel every minute to reduce OLED burn-in.

## License

[MIT](LICENSE)
