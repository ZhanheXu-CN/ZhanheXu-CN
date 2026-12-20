<picture>
  <source media="(max-width: 680px)" srcset="./assets/wafer-mobile.jpg">
  <img src="./assets/wafer.jpg" width="100%" alt="Zhanhe Xu — a silicon wafer in a Swiss object poster">
</picture>

Hi, I’m Zhanhe. I design digital circuits for high-performance memory systems. &nbsp; [中文](./README.zh-CN.md)

Most of my RTL is in **Verilog** and **SystemVerilog**. I use VCS for simulation and **Verdi** for debugging.

The two edge AI projects pinned below grew out of my final-year project, a small neural network accelerator. I used SpinalHDL for the hardware, Python for the compiler and C for the firmware.

Later I paired the accelerator with a RISC-V core on an FPGA and plugged in a microphone. Now when I say “up”, [all eight LEDs light up](https://github.com/ZhanheXu-CN/TinyML_SOC/blob/main/docs/verification.md#最终命令与-led-回读). “Down” turns them off.

![“One” lights one LED, “up” lights all eight, and “down” turns them all off.](./assets/leds.svg)

<details>
<summary>More about my FPGA setup</summary>

I use Scala with SpinalHDL to generate Verilog, Verilator for lint checks and Tcl to automate builds. On the Zybo I use Vivado and Vitis. On the Tang Primer 25K I use Gowin EDA.

I also write tools that turn interface specs into timing diagrams.

</details>
