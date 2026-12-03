# STM32 Embedded Projects

Firmware for an STM32L4 Nucleo-64 board, written in C on the STM32Cube HAL and set up with STM32CubeMX / STM32CubeIDE. Each folder holds the application source for one project; the generated HAL drivers, startup code, and linker scripts are not included.

| Project | Description | Peripherals |
|---|---|---|
| [`button-counter`](button-counter) | While the user button (PC13) is held, blinks LD2 and an external LED on PB0 and prints a running count over the ST-LINK virtual COM port | GPIO, USART2 |
| [`hex-counter`](hex-counter) | Drives an external 7-segment display. Shows 0-F on reset, then idles with a 250 ms decimal-point heartbeat. PA10 toggles counting mode; presses on PA9 are edge-detected, debounced, shown in hex, and logged over UART | GPIO, USART2 |
| [`reaction-timer`](reaction-timer) | Reaction-time game. A button interrupt starts a round, the display counts down 3-2-1, waits a random 1-4 s, then lights LD2 and times the response with 1 ms timer interrupts. The result is printed over UART | EXTI, TIM3 interrupt, GPIO, USART2 |
| [`imu-data-stream`](imu-data-stream) | Reads the ISM330DHCX IMU on an X-NUCLEO-IKS02A1 shield. While the button is held, streams accelerometer and gyroscope X/Y/Z values as space-separated integers at 25 Hz for logging or plotting | X-CUBE-MEMS1 BSP, EXTI, virtual COM port |

All serial output is 115200 baud, 8N1.

## 7-segment wiring

`hex-counter` and `reaction-timer` drive a common-cathode display directly from GPIO (segments are active high):

| Segment | A | B | C | D | E | F | G | DP |
|---|---|---|---|---|---|---|---|---|
| Pin | PB0 | PB3 | PA0 | PA1 | PA4 | PA8 | PB5 | PB4 |

`hex-counter` also uses two push buttons to ground on PA10 (mode toggle) and PA9 (count), with internal pull-ups enabled.

## Building

1. Create an STM32CubeIDE project for your STM32L4 Nucleo board.
2. In CubeMX, enable the peripherals listed for the project (USART2 for the virtual COM port, TIM3 and the PC13 EXTI line for `reaction-timer`, and the X-CUBE-MEMS1 pack with the IKS02A1 BSP for `imu-data-stream`).
3. Generate code, then replace the generated `main.c` (and `stm32l4xx_it.c` / `app_mems.c` where present) with the files from the project folder.
4. Build, flash, and open a serial terminal on the Nucleo's virtual COM port.
