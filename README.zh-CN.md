<picture>
  <source media="(max-width: 680px)" srcset="./assets/wafer-mobile.jpg">
  <img src="./assets/wafer.jpg" width="100%" alt="Zhanhe Xu，硅晶圆实物海报">
</picture>

你好，我是 Zhanhe Xu，做数字芯片设计，方向是高性能存储系统。 &nbsp; [English](./README.md)

我平时用 **Verilog** 和 **SystemVerilog** 写 RTL，用 VCS 跑仿真，在 **Verdi** 里看波形、查问题。

置顶的两个边缘 AI 项目都是从毕设接着做下来的。当时我用 SpinalHDL 写了个小 NPU，又用 Python 写了编译器，用 C 写了固件。

后来我把这个 NPU 和一颗 RISC-V 核放到同一块 FPGA 上，接了个麦克风。现在对着板子说声 “up”，[八盏灯就全亮了](https://github.com/ZhanheXu-CN/TinyML_SOC/blob/main/docs/verification.md#最终命令与-led-回读)。说声 “down”，灯就灭了。

![说 one 亮一盏灯，说 up 八盏全亮，说 down 全部熄灭。](./assets/leds.svg)

<details>
<summary>我的 FPGA 开发环境</summary>

我用 Scala 写 SpinalHDL，生成 Verilog 后用 Verilator 做静态检查，构建脚本用 Tcl。Zybo 这块板子用 Vivado 和 Vitis，Tang Primer 25K 用 Gowin EDA。

我也写些小工具，比如把接口规格里的时序要求画成时序图。

</details>
