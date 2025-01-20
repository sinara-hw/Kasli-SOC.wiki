# Kasli-SOC

Design files (schematics, PCB layouts, BOMs) can be found at [Kasli-SOC/releases](https://github.com/sinara-hw/Kasli-SOC/releases).

* M-Labs port of ARTIQ to Kasli-SOC ([link](https://git.m-labs.hk/M-Labs/artiq-zynq))
* Tips on compiling and flashing Kasli-SOC ([link](https://github.com/sinara-hw/Kasli-SOC/wiki/compiling-and-flashing))

## Overview

Kasli-SOC is an ARTIQ core device for EEM peripherals. It provides a superset of the features of [Kasli v2](https://github.com/sinara-hw/Kasli/wiki) with the following notable differences. 
Board features:
- FPGA is a Xilinx XC7Z030 SoC
- RJ45 10/100/1000T Ethernet -- this is the default network interface for master (Kasli defaults to SFP0)
- USB 2.0 connector (PS UART, PL UART, JTAG)
- FLASH memory is located on a removable micro-SD card
- Two DIP switches toggle between booting from FLASH vs JTAG over USB
- Two jumpers
    - PS_POR_B must be set for [POR reset](https://github.com/m-labs/artiq/issues/2250) via the FTDI USB-JTAG chip 
    - PS_SRST_B -- unknown function

## Comparison with Kasli v2

|            |  Kasli v2             | Kasli-SOC |
|------------|-----------------------|--------------|
|Chipset     |  XC7A100T             | Zynq XC7Z030 |
|7 Series PL Equivalent| Atrix 7     | Kintex 7 |
|Logic Cells | 101,440               | 125,000|
|total block ram| 4.86 Mb            | 9.3Mb| 
|DSP slices  | 240                   | 400 | 
|uP| 0             |2 (*) |

(*) Kasli-SOC has two hard-core microprocessors: ARM Cortex-A9 MPCore up to 1 GHz with NEON SIMD Engine and single+double FPU.



![](https://m-labs.hk/images/origin/kasli-soc.jpg?h=289ee001bc2cf1d795da6238826360f9ce4c6ef39da0c114857bd518730ec225)

## ARTIQ Support Status
* ARTIQ support for this board is excellent as of 1/2025  ([link](https://m-labs.hk/artiq/manual/building_developing.html)).
* Note that ARTIQ support is [not yet merged](https://github.com/m-labs/artiq/issues/2258) for this board. So the build and flashing steps differ from Kasli. 
* Note that the ARTIQ support does not support LED LD2 ([link](https://github.com/m-labs/artiq/issues/2245))([link](https://github.com/m-labs/artiq/pull/2262#issuecomment-1784595538)).  
* Note that ARTIQ [does not support](https://github.com/m-labs/artiq/issues/2247) Ethernet over SFP. 
* The micro-SD FLASH card is required even if you boot via USB+Ethernet as that's where configuration information is stored (eg IP address). 
