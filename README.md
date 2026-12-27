# RISC-V AI Accelerator SoC

A RISC-V system-on-chip with a hardware neural-network accelerator, implemented and verified on an **Arty A7 FPGA**.

## Highlights

- **RV32I** RISC-V CPU core
- **TinyLeNet** CNN accelerator for MNIST handwritten-digit recognition
- **97.60%** MNIST inference accuracy
- Deployed and validated on the Digilent **Arty A7** FPGA board

## Overview

This project integrates a general-purpose RV32I processor with a dedicated TinyLeNet accelerator, exploring hardware/software co-design for edge AI: the CPU handles control flow while the accelerator offloads convolution and fully-connected inference.

## Tech Stack

- Verilog / FPGA design (Arty A7)
- RISC-V RV32I
- TinyLeNet CNN

## More

Project write-up, photos, and demos: https://jacksonchen-tw.github.io

> Source code and design files will be added after cleanup.
