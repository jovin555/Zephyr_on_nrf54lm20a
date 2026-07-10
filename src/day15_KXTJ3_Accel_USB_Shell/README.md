# KXTJ3-1057 Accelerometer with USB Shell

Day 15 example: custom I2C driver for the KXTJ3-1057 3-axis accelerometer,
exposed through a Zephyr Shell over USB CDC-ACM.

## Wiring (nRF54LM20 DK)
| KXTJ3-1057 | nRF54LM20 DK                |
|------------|-----------------------------|
| VDD        | 3.3V                        |
| GND        | GND                         |
| SDA        | i2c21 SDA (check DK pinout) |
| SCL        | i2c21 SCL (check DK pinout) |
| ADDR       | GND (→ 0x0E)                |

If ADDR is tied to 3.3V, change `KXTJ3_ADDR` in `main.c` to `KXTJ3_ADDR_HIGH`.

## Build and flash
```bash
west build -b nrf54lm20dk/nrf54lm20a/cpuapp
west flash
```

## Connect
Open the USB serial port that appears after flashing.
- Linux:   `minicom -D /dev/ttyACM0`
- macOS:   `screen /dev/tty.usbmodem*`
- Windows: PuTTY on the new COMx port

## Shell commands
```
accel whoami          → Read WHO_AM_I (expect 0x35)
accel read            → Single X Y Z reading in mg
accel stream 20       → Stream 20 readings at 200 ms intervals
accel range 4         → Switch to ±4g measurement range
help                  → List all available commands
```
