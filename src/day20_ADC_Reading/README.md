# ADC Reading

Day 20: reads analog voltage from AIN2 every second and logs
the raw count and millivolt value.

## Wiring
Connect a signal (0–3.3V) or potentiometer wiper to the AIN2 pin on the
nRF54LM20 DK (check the DK pinout for the exact header pin).

## Build and flash
```bash
west build -b nrf54lm20dk/nrf54lm20a/cpuapp
west flash
```
