# BLE Peripheral Advertising

Day 18: nRF54LM20A advertises as "MyZephyrDevice" and restarts advertising
after each disconnection.

## Build and flash
```bash
west build -b nrf54lm20dk/nrf54lm20a/cpuapp
west flash
```

## Test
Open nRF Connect (Android/iOS) → Scanner → find "MyZephyrDevice".
Connect and disconnect — confirm advertising restarts automatically.
