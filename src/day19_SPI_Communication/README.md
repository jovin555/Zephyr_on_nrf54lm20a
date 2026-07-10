# SPI Communication

Day 19: Read JEDEC ID from a W25Q SPI NOR flash, then write and read back data.

## Wiring (nRF54LM20 DK)
| W25Q pin | nRF54LM20 DK pin       |
|----------|------------------------|
| MOSI (DI)| spi1 MOSI (check DK pinout) |
| MISO (DO)| spi1 MISO (check DK pinout) |
| SCK (CLK)| spi1 SCK (check DK pinout)  |
| CS  (/CS)| spi1 CS (check DK pinout)   |
| VCC      | 3.3V                   |
| GND      | GND                    |

## Build and flash
```bash
west build -b nrf54lm20dk/nrf54lm20a/cpuapp
west flash
```
