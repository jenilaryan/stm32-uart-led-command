# STM32 UART LED Command Parser

## Overview

This project demonstrates UART communication on the STM32 NUCLEO-F446RE development board using the STM32 HAL library.

A serial terminal connected over UART accepts simple text commands. The firmware parses each command and controls the onboard LED accordingly.


---

## Features

* UART communication (USART2)
* Command parser using string comparison
* LED control through GPIO
* Command echo over UART
* Error handling for unknown commands
* Written in Embedded C using STM32 HAL

---

## Hardware

* STM32 NUCLEO-F446RE
* ARM Cortex-M4
* ST-LINK debugger
* USB connection to PC

---

## Software

* STM32CubeIDE
* STM32 HAL Drivers
* Embedded C
* Git
* Ubuntu Linux

---

## UART Configuration

| Parameter | Value  |
| --------- | ------ |
| Baud Rate | 115200 |
| Data Bits | 8      |
| Parity    | None   |
| Stop Bits | 1      |

---

## Supported Commands

| Command | Action                    |
| ------- | ------------------------- |
| LEDON   | Turns the onboard LED ON  |
| LEDOFF  | Turns the onboard LED OFF |

Any unknown command returns an error message.

---


## Example

```
> LEDON
LED ON

> LEDOFF
LED OFF

> TEST
Unknown Command
```


---

## Author

Aryan Padiyal

GitHub: https://github.com/jenilaryan

