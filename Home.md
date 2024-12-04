# Sine generator and shortwave radio transmitter
![20241201_183933](https://github.com/user-attachments/assets/da7a3b5b-a8a5-4cc0-9363-f5becb10b695)
This article describes a method for generating a sinusoidal signal on an FPGA through the use of ROM memory. And a real example of using this generator for an RTTY shortwave radio transmitter (Radioteletype. - Ed.). A method for transmitting the frequency value from the microcontroller to the FPGA via SPI (English Serial Peripheral Interface, SPI bus — serial peripheral interface, SPI bus - Ed.) will be described. The LilyGO T-FPGA debugging board is used, which includes the GW1NSR-LV4CQN48PC6/I5 FPGA and the ESP32-S3 microcontroller, a DAC904-based DAC, the GOWIN FPGA Designer ide, Visual Studio Code with the PlatformIO extension and matlab 2020.

## Sine Generator
When implementing this generator, you can build on this [article](https://programmersought.com/article/97073878178/) (the link works every other time. It doesn't open from a work computer, but it opens from a home computer. - Editor's note.). The [Marsohod blog](https://marsohod.org/) can be of great help in mastering the GOWIN FPGA. As a source project for FPGAs, you can use the [example](https://github.com/Xinyuan-LilyGO/T-FPGA/tree/main/example/FPGA/led) for T-FPGA. But you need to pay attention to the Constraints file. In this example, the clk signal is connected to the button (46 number in the diagram). To work from quartz, you need to connect to number 45. All this is available in the [diagrams](https://github.com/Xinyuan-LilyGO/T-FPGA/tree/main/schematic):

![2024-12-03_13-12-28](https://github.com/user-attachments/assets/d61a0fc5-c10e-42cd-b4be-d6597608d52a)

`//Copyright (C)2014-2021 Gowin Semiconductor Corporation.`

`//All rights reserved. `

`//File Title: Physical Constraints file`

`//GOWIN Version: 1.9.8.01`

`//Part Number: GW1NSR-LV4CQN48PC6/I5`

`//Device: GW1NSR-4C`

`//Created Time: Tue 02 21 14:47:43 2023`


`IO_LOC "clk" 45; // это выход кварца 27 МГц`

`IO_PORT "clk" IO_TYPE=LVCMOS33 PULL_MODE=UP;`

To create a ROM memory, you need to open the tools -> IP Core Generator menu or click the icon on the toolbar. Next, open Memory -> Block Memory -> pROM.

![ca0e387f1277e99499e6c92ac7ab3c03](https://github.com/user-attachments/assets/897d7122-415b-4649-9592-cee532c6216a)

Double-clicking on pROM opens a dialog box. The necessary parameters are specified in the window. The example uses 4096 12-bit samples (the DAC904 DAC is 14-bit and it is better to use 14-bit samples for it. - Editor's note.). 

![f2053f4190b5db692dd894b5151aa504](https://github.com/user-attachments/assets/c7c5c735-ed31-4302-ba49-26b1b4e6a246)

