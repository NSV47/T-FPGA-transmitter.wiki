# Using Cortex-M3 hard core processor in GOWIN FPGA

The article describes the experience of using an ARM core embedded in a GOWIN GW1NSR-4C FPGA as a general-purpose processor for generating a PSK31 signal. The signal is generated using a sine wave generator, which was described in the previous [article](https://github.com/NSV47/T-FPGA-transmitter/wiki#sine-generator-and-shortwave-radio-transmitter). The LilyGO T-FPGA debugging board is used, which includes the GW1NSR-LV4CQN48PC6/I5 FPGA, a DAC904-based DAC, the GOWIN FPGA Designer ide, and the [GMD educational version](https://www.gowinsemi.com/en/support/database/1331/).

If you have any questions about launching an ARM core in a GOWIN FPGA, studying the [official GOWIN website](https://www.gowinsemi.com/en/support/arm/) will lead you to the [GitHub page](https://github.com/verilog-indeed/gowin_fpga_tutorials/tree/main/gowin_empu). The README file describes in sufficient detail the process of launching an ARM core in a GW1NSR-LV4CQN48PC6/I5 FPGA and several example programs.

To control the sine generator in the FPGA and generate psk modulation, you can use the built-in ARM core Cortex-m3. To link the processor logic and FPGA logic, you can use the SPI interface. When adding an IP MCU to the design, it is necessary to additionally include an SPI bus:

![5d32ee846b99cf11b69610f70cac2914](https://github.com/user-attachments/assets/d4df8a00-41be-4e6b-a0b1-40bca0cb0f97)
