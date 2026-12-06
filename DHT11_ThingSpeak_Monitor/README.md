# 🌡️ DHT11 Temperature & Humidity Monitor (ESP8266 + ThingSpeak)

An IoT weather station built on the **ESP8266 (NodeMCU)** and a **DHT11** sensor. It reads temperature and humidity, prints them to the Serial Monitor and uploads them to a **ThingSpeak** channel over Wi-Fi so you can view live charts from anywhere.

## Features

- Temperature (°C) and humidity (%) measurement with a DHT11
- Uploads to ThingSpeak (`field1` = temperature, `field2` = humidity)
- Serial Monitor output for debugging
- Wi-Fi connectivity via ESP8266
- Credentials kept out of the code in a git-ignored `secrets.h`

## Hardware Required

| Component | Qty |
|-----------|-----|
| NodeMCU ESP8266 (or compatible) | 1 |
| DHT11 sensor (module or bare sensor) | 1 |
| 10 kΩ resistor (only for a bare 4-pin DHT11) | 1 |
| Jumper wires, breadboard | – |

## Wiring

| DHT11 | NodeMCU | GPIO |
|-------|---------|------|
| VCC | 3V3 | – |
| GND | GND | – |
| DATA | D3 | 0 |

See [docs/wiring.md](docs/wiring.md) for notes on the boot pin and pull-up resistor.

## Software Requirements

- [Arduino IDE](https://www.arduino.cc/en/software)
- ESP8266 board package (add `http://arduino.esp8266.com/stable/package_esp8266com_index.json` in *Preferences → Additional Boards Manager URLs*, then install **esp8266** from Boards Manager)
- Libraries (Library Manager): **DHT sensor library** (Adafruit) and **Adafruit Unified Sensor**

## ThingSpeak Setup

1. Create a free account at [thingspeak.com](https://thingspeak.com).
2. Create a **New Channel** and enable two fields:

   | Field | Name |
   |-------|------|
   | Field 1 | Temperature |
   | Field 2 | Humidity |

3. Open the **API Keys** tab and copy the **Write API Key**.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/DHT11_ThingSpeak_Monitor.git
   cd DHT11_ThingSpeak_Monitor
   ```
2. Go into the sketch folder and create your secrets file:
   ```bash
   cd DHT_Sensor
   cp secrets.example.h secrets.h
   ```
3. Edit `secrets.h` with your Wi-Fi name, Wi-Fi password and ThingSpeak Write API key.
4. Open `DHT_Sensor/DHT_Sensor.ino` in the Arduino IDE.
5. Select **Tools → Board → NodeMCU 1.0 (ESP-12E Module)** and the correct port.
6. Upload, then open the Serial Monitor at **115200 baud**.

> `secrets.h` is in `.gitignore`, so your credentials are never pushed to GitHub.

## Expected Output

```
Connecting to
<your wifi name>
.....
WiFi connected
Temperature: 28.00 degrees Celcius, Humidity: 62.00%. Send to Thingspeak.
Waiting...
```

## Update Interval (important)

The sketch ends each loop with `delay(1000)`, but a free ThingSpeak channel accepts **one update every 15 seconds**. Faster updates are ignored by ThingSpeak. For reliable logging change the last line of `loop()` to:

```cpp
delay(15000);
```

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `Failed to read from DHT sensor!` | Check wiring and power, add the 10 kΩ pull-up on bare sensors, make sure the sensor type is `DHT11`. |
| Stuck on `....` while connecting | Wrong Wi-Fi name/password, or a 5 GHz-only network (ESP8266 supports 2.4 GHz only). |
| No data on ThingSpeak | Check the Write API key and that fields 1 and 2 are enabled. Respect the 15 s limit. |
| Upload or boot fails | Disconnect the DATA wire on D3 (GPIO0) while uploading. |

## Project Structure

```
DHT11_ThingSpeak_Monitor/
├── DHT_Sensor/
│   ├── DHT_Sensor.ino         # Main sketch
│   └── secrets.example.h      # Credentials template (copy to secrets.h)
├── docs/
│   └── wiring.md              # Wiring guide
├── .gitignore
├── LICENSE
└── README.md
```

## Future Improvements

- Use the HTTPS ThingSpeak endpoint or the ThingSpeak library
- Add an OLED/LCD display for local readings
- Switch to a DHT22 for better accuracy
- Low-power operation with deep sleep between uploads

## License

Released under the [MIT License](LICENSE).
