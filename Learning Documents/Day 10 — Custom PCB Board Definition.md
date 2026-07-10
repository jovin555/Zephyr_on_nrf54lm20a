# Day 10 — Custom PCB Board Definition

## Goal
Learn how to define a custom PCB as a named Zephyr board target so that your hardware is fully described by Device Tree and Kconfig rather than relying on a stock evaluation kit.

## What you will learn
- The file structure required for a custom board
- How to write a board-level `.dts` and `_defconfig`
- How to register GPIO, UART, I2C, and SPI peripherals for your PCB
- How to build and flash targeting your custom board name

## Overview
When you design your own PCB around a chip like the nRF54LM20A, you create a board definition that tells Zephyr exactly which peripherals are wired up and how. This replaces the DK-specific assumptions in `nrf54lm20dk/nrf54lm20a/cpuapp`.

### Required file structure

```
boards/
└── arm/
    └── my_custom_board/
        ├── Kconfig.board          ← board name declaration
        ├── Kconfig.defconfig      ← default Kconfig symbols
        ├── board.cmake            ← flash runner (JLink, OpenOCD, etc.)
        ├── my_custom_board.dts    ← hardware description
        ├── my_custom_board.yaml   ← board metadata
        └── my_custom_board_defconfig  ← minimal kernel config
```

### my_custom_board.dts (skeleton)
```dts
/dts-v1/;
#include <nordic/nrf54lm20a_cpuapp.dtsi>
#include <zephyr/dt-bindings/gpio/gpio.h>
#include <zephyr/dt-bindings/i2c/i2c.h>

/ {
    model = "My Custom nRF54LM20A Board";
    compatible = "my-company,my-custom-board";

    chosen {
        zephyr,console = &uart20;
        zephyr,shell-uart = &uart20;
        zephyr,sram = &sram0;
        zephyr,flash = &flash0;
    };

    leds {
        compatible = "gpio-leds";
        led0: led_0 {
            /* Update pin number to match your schematic */
            gpios = <&gpio0 13 GPIO_ACTIVE_LOW>;
            label = "Status LED";
        };
    };

    aliases {
        led0 = &led0;
    };
};

&uart20 {
    status = "okay";
    compatible = "nordic,nrf-uarte";
    current-speed = <115200>;
    pinctrl-0 = <&uart20_default>;
    pinctrl-1 = <&uart20_sleep>;
    pinctrl-names = "default", "sleep";
};

&i2c21 {
    status = "okay";
    pinctrl-0 = <&i2c21_default>;
    pinctrl-1 = <&i2c21_sleep>;
    pinctrl-names = "default", "sleep";
    clock-frequency = <I2C_BITRATE_FAST>;
};

&gpio0 {
    status = "okay";
};

&gpio1 {
    status = "okay";
};
```

Note the peripheral instance labels: the nRF54LM20A does not expose bare `uart0`/`i2c0` like the nRF52840 did — the console UART instance is `uart20` and the general-purpose I2C instance used here is `i2c21`. Pin numbers above are illustrative placeholders — update them to match your own PCB schematic.

### Kconfig.board
```kconfig
config BOARD_MY_CUSTOM_BOARD
    bool "My Custom nRF54LM20A Board"
    select SOC_NRF54LM20A
```

### board.cmake
```cmake
board_runner_args(jlink "--device=NRF54LM20A_XXAA" "--speed=4000")
include(${ZEPHYR_BASE}/boards/common/jlink.board.cmake)
```

### my_custom_board_defconfig
```kconfig
CONFIG_SOC_SERIES_NRF54LX=y
CONFIG_SOC_NRF54LM20A=y
CONFIG_BOARD_MY_CUSTOM_BOARD=y
CONFIG_SYS_CLOCK_HW_CYCLES_PER_SEC=128000000
CONFIG_GPIO=y
CONFIG_SERIAL=y
CONFIG_UART_NRFX=y
CONFIG_PINCTRL=y
```

### my_custom_board.yaml
```yaml
identifier: my_custom_board
name: My Custom nRF54LM20A Board
type: mcu
arch: arm
toolchain:
  - zephyr
  - gnuarmemb
ram: 511
flash: 2036
supported:
  - gpio
  - uart
  - i2c
  - spi
```
`ram` and `flash` are given in KiB — the nRF54LM20A `cpuapp` target has 511 KiB of RAM and 2036 KiB of flash available (compared to 256 KB RAM / 1 MB flash on the older nRF52840).

### Building for your custom board
Place the `boards/` directory either:
- Inside your application directory, or
- In a separate module registered via `west.yml`

Then build with:
```bash
west build -b my_custom_board
```

### Pin control (nRF54LM20A specific)
nRF54LM20A uses `pinctrl` to assign peripheral functions to physical pins, same as nRF52840 did. Add a `pinctrl` block to your `.dts`:
```dts
&pinctrl {
    uart20_default: uart20_default {
        group1 {
            psels = <NRF_PSEL(UART_TX, 0, 6)>,
                    <NRF_PSEL(UART_RX, 0, 8)>;
        };
    };
    uart20_sleep: uart20_sleep {
        group1 {
            psels = <NRF_PSEL(UART_TX, 0, 6)>,
                    <NRF_PSEL(UART_RX, 0, 8)>;
            low-power-enable;
        };
    };
    i2c21_default: i2c21_default {
        group1 {
            psels = <NRF_PSEL(TWIM_SDA, 0, 26)>,
                    <NRF_PSEL(TWIM_SCL, 0, 27)>;
        };
    };
    i2c21_sleep: i2c21_sleep {
        group1 {
            psels = <NRF_PSEL(TWIM_SDA, 0, 26)>,
                    <NRF_PSEL(TWIM_SCL, 0, 27)>;
            low-power-enable;
        };
    };
};
```
Replace pin numbers with those from your PCB schematic.

## Why this matters
Every production product needs a custom board definition. Keeping hardware description in DTS and Kconfig means your application code stays portable and board-agnostic.

## Practice tasks
1. Copy the `nrf54lm20dk` board directory from the Zephyr tree and rename it to `my_custom_board`.
2. Change the LED GPIO pin to match a pin on your schematic.
3. Build `src/day10_Custom_PCB_Board_Definition` targeting `my_custom_board`.

## Example folder
View the complete source code on GitHub: [src/day10_Custom_PCB_Board_Definition](https://github.com/jovin555/Zephyr_on_nrf54lm20a/tree/main/src/day10_Custom_PCB_Board_Definition)

## Next topic
Tomorrow we enable USB CDC-ACM so the board can communicate with a PC over USB.
