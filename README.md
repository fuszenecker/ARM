# 🦾 ARM microcontroller examples

**Bare-metal ARM, one small step at a time.** Startup code, linker scripts, interrupts, PWM, ADC, serial
ports, displays, CAN and even a small kernel: dozens of example projects for five platforms, written
between about 2007 and 2011, with the lectures they were made for.

Most examples use no IDE and no hidden framework. You can see everything between reset and `main()`.

## Where to start

| You want to | Go to |
| --- | --- |
| Learn how an ARM program starts | [The lecture series](#-the-lecture-series-from-reset-to-blinky) |
| See one peripheral in isolation | [ATMEL](#atmel-at91sam7-arm7tdmi) or [NXP](#nxp-lpc2103-arm7tdmi) |
| Work with Cortex-M3 | [STM32](#stm32-cortex-m3) |
| Understand the ARM families | [Two-page overview](ARM_Common/ARM_áttekintés.pdf) (Hungarian) |
| Get a quick introduction | [Slides in English](ARM_Common/Prezentation%20%28EPAM%29/Embedded%20%28Opus%201%29.pdf), 49 pages, 2011 |

## 🎓 The lecture series: from reset to blinky

Each step adds exactly one idea. The code is for Luminary (now Texas Instruments) Cortex-M3 chips, and is
in [`ARM_Common/Prezentation (Kandó)/ARM2_előadás_a_Kandóban`](ARM_Common/Prezentation%20%28Kandó%29/ARM2_előadás_a_Kandóban).

| Step | Topic |
| --- | --- |
| 01 | ARM and Thumb instructions |
| 02 | Startup code in assembly |
| 03 | Startup code in C, and the linker script |
| 04 | The Makefile |
| 05 | Initialising global variables |
| 06 | Blinking an LED with a delay loop |
| 07 | Blinking an LED with an interrupt |
| 08 | Why `volatile` matters |
| 09 | Building with Clang |
| 10 | Debugging |

Next to it, [`MemoryAllocator`](ARM_Common/Prezentation%20%28Kandó%29/MemoryAllocator) is a small C++
template allocator with a stress test. The slides are from 2011.

## Examples by platform

### ATMEL AT91SAM7 (ARM7TDMI)

In [`ARM_ATMEL`](ARM_ATMEL):

| Example | Topic |
| --- | --- |
| `00`, `01` | Minimal programs |
| `02_MainOsc`, `06_PLL` | Clock: quartz oscillator and PLL |
| `03`–`05_Interrupt` | Interrupt handling, step by step |
| `07_TFT` | Driving a TFT panel directly |
| `08_Motor` | Motor control |
| `09_USART` | Serial port |
| `10_RAM_func` | Running a function from RAM |
| `11_Float` | Floating-point calculations |
| `12_Project_I` | Digitally controlled power supply; see the [Project1 repository](https://github.com/fuszenecker/Project1) |
| `hg8lhs_jtag2` | A home-made JTAG programmer for the ATmega16 |

### NXP LPC2103 (ARM7TDMI)

In [`ARM_NXP`](ARM_NXP):

| Example | Topic |
| --- | --- |
| `00_Blinky_IRQ` | Blinking with a timer interrupt |
| `01_PWM_MAT2.0`, `09_PWM` | PWM |
| `02_USART`, `06_USART_ColourMenu` | Serial port, coloured terminal menu |
| `03_USART_TR-RS232` | Devices in a ring on one serial port, with the PC program |
| `04_ADC` | Analogue input, with the PC program |
| `05_Thumb` | Mixing ARM and Thumb code |
| `07_Display`, `08_Motor` | Display, motor control |
| `LPC210x` | Shared library: PLL, ADC, PWM, USART, interrupts, 7-segment display |

### STM32 (Cortex-M3)

In [`ARM_STM32`](ARM_STM32):

| Example | Topic |
| --- | --- |
| `Blinky`, `PWM`, `ARM_CORTEX-M3` | First steps |
| `C++`, `C+++ASM` | C++ on bare metal, and mixed with assembly |
| `CAN_test`, `Serial-CAN`, `Serial-CAN-UI` | CAN bus, and a serial-CAN adapter with a PC interface |
| `LCD` | TFT display on the FSMC memory interface |
| `FC`, `FC2` | Forward error correction with Galois-field arithmetic, in C and C++ |
| `Firmware` | A small kernel: scheduler, semaphores, queues, system calls, MPU; also for Luminary chips |
| `Power Supply` | Converter firmware; see the [DiplomaThesis repository](https://github.com/fuszenecker/DiplomaThesis) |
| `library` | Peripheral drivers on top of ST's library |

### BeagleBoard (Cortex-A8, Linux)

[`serial-router`](ARM_BeagleBoard/serial-router) makes a serial port available over TCP:

```bash
cd ARM_BeagleBoard/serial-router
make CC="gcc -std=gnu17"      # the option is needed from GCC 15 on
./seriald -s /dev/ttyUSB0 -S 115200 -p 1002
```

The connection has no password or encryption, so use it only on a trusted network. Ports below 1024 need
root privileges.

## Building the microcontroller examples

```bash
sudo apt install gcc-arm-none-eabi openocd gdb-multiarch
```

1. Set the compiler in the example's `Makefile`. The originals use `arm-elf-gcc` or `/usr/local/arm/bin/arm-gcc`;
   today the prefix is `arm-none-eabi-`.
2. Run `make`. The code was written for GCC 4, so expect to fix a few things for a current version.
3. Program the chip with OpenOCD. The included configuration files (`config`, `openocd.cfg`) are for old
   OpenOCD versions; take the current ones for your board from OpenOCD's own `scripts` folder.

**Always check the memory addresses and clock settings against your own chip before programming it.**

## License

[MIT](LICENSE) for the author's own work. Manufacturer libraries, header files and data sheets keep
their own copyright and licence terms.
