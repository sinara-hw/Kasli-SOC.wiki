# Kasli-SOC

Design files (schematics, PCB layouts, BOMs) can be found at [Kasli-SOC/releases](https://github.com/sinara-hw/Kasli-SOC/releases).

## Overview

Kasli-SOC is an ARTIQ core device for EEM peripherals. It provides a superset of the features of [Kasli v2](https://github.com/sinara-hw/Kasli/wiki) with the following notable differences. 
Board features:
- FPGA is a Xilinx XC7Z030 SoC
- RJ45 10/100/1000T Ethernet 
- USB 2.0 connector (PS UART, PL UART, JTAG)
- FLASH memory is located on a removable micro-SD card
- Two DIP switches toggle between booting from FLASH vs JTAG over USB

## Comparison with Kasli v2

|  |  Kasli v2 | Kasli-SOC |
|Chipset |  XC7A100T | Zynq XC7Z030 |
|7 Series PL Equivalent| Atrix 7 | Kintex 7 |
|Logic Cells | 101,440 | 125,000|
|# 36 kB block ram| 135| 755| 



![](https://m-labs.hk/images/origin/kasli-soc.jpg?h=289ee001bc2cf1d795da6238826360f9ce4c6ef39da0c114857bd518730ec225)
