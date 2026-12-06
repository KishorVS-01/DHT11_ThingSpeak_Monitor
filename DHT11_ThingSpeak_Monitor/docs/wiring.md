# Wiring Guide (NodeMCU ESP8266 + DHT11)

| DHT11 pin | NodeMCU pin | GPIO |
|-----------|-------------|------|
| VCC (+)   | 3V3         | –    |
| GND (-)   | GND         | –    |
| DATA      | D3          | 0    |

## Notes
- The sketch uses `DHTPIN 0`, which is **GPIO0 = D3** on a NodeMCU.
- GPIO0 is a boot-mode pin: it must be HIGH at power-up. A DHT11 module with its built-in pull-up resistor is normally fine. If you use a bare 4-pin DHT11, add a 10 kΩ pull-up between DATA and 3V3. If upload fails, disconnect the DATA wire temporarily.
- A DHT11 measures temperature 0–50 °C (±2 °C) and humidity 20–90 % (±5 %). For better accuracy use a DHT22 and change `DHT11` to `DHT22` in the sketch.
