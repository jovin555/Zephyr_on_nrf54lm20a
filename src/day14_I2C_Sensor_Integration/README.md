# I2C Sensor Integration

Day 14 example: reads temperature, pressure, and humidity from a BME280 over I2C
and logs the values every 2 seconds.

## Wiring (nRF54LM20 DK)
| BME280 pin | nRF54LM20 DK pin      |
|------------|-----------------------|
| VCC        | 3.3V                  |
| GND        | GND                   |
| SDA        | i2c21 SDA (check DK pinout) |
| SCL        | i2c21 SCL (check DK pinout) |

If your BME280 module has SDO pulled high, change `reg = <0x76>` to `<0x77>` in app.overlay.

## Build and flash
```bash
west build -b nrf54lm20dk/nrf54lm20a/cpuapp
west flash
```
