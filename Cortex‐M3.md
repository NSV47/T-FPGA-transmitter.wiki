# Using Cortex-M3 hard core processor in GOWIN FPGA

The article describes the experience of using an ARM core embedded in a GOWIN GW1NSR-4C FPGA as a general-purpose processor for generating a PSK31 signal. The signal is generated using a sine wave generator, which was described in the previous [article](https://github.com/NSV47/T-FPGA-transmitter/wiki#sine-generator-and-shortwave-radio-transmitter). The LilyGO T-FPGA debugging board is used, which includes the GW1NSR-LV4CQN48PC6/I5 FPGA, a DAC904-based DAC, the GOWIN FPGA Designer ide, and the [GMD educational version](https://www.gowinsemi.com/en/support/database/1331/).

If you have any questions about launching an ARM core in a GOWIN FPGA, studying the [official GOWIN website](https://www.gowinsemi.com/en/support/arm/) will lead you to the [GitHub page](https://github.com/verilog-indeed/gowin_fpga_tutorials/tree/main/gowin_empu). The README file describes in sufficient detail the process of launching an ARM core in a GW1NSR-LV4CQN48PC6/I5 FPGA and several example programs.

To control the sine generator in the FPGA and generate psk modulation, you can use the built-in ARM core Cortex-m3. To link the processor logic and FPGA logic, you can use the SPI interface. When adding an IP MCU to the design, it is necessary to additionally include an SPI bus:

![5d32ee846b99cf11b69610f70cac2914](https://github.com/user-attachments/assets/d4df8a00-41be-4e6b-a0b1-40bca0cb0f97)

*Fig. Configuring SPI in IP generator*

As a test of operation, you can use an [example](https://github.com/Xinyuan-LilyGO/T-FPGA/tree/main/example)from LiLyGO, in which the flashing of an LED connected to an FPGA is controlled from a microcontroller. In the original example, the ESP32-S3 microcontroller is located on the debugging board. For the current experiment, it is proposed to use the built-in Cortex-M3 FPGA.

> In fact, the author has done more intermediate experiments. For example, when the Cortex-M3 was first launched, a classic LED flashing was programmed into the FPGA directly from the microcontroller. To do this, the `led` signal was included directly in the Gowin_EMPU_Top instance `.gpio(led)` (not the output register `output reg led` as in the example, namely `output led` . Otherwise, synthesis will fail, because the Cortex-M3 instance does not allow registers to be enabled as GPIOs. - Author's note) .

## An interim experiment. Cortex-M3 SPI blink

After adding the MCU instance to the top-level design file, the MCU signals must be connected to the appropriate top-level ports.

    wire				cs;
    wire				sck;
    wire				MOSI;
    wire				MISO;
    wire           [7:0]gpio;
    
    //--------Copy here to design--------
    
    Gowin_EMPU_Top cortexM3_inst(
        .sys_clk(clk_60M),   //input sys_clk
        .gpio(gpio[7:0]),    //inout [15:0] gpio
        .uart0_rxd(1'b1),    //input uart0_rxd
        .uart0_txd(UART_TX), //output uart0_txd
        .mosi(MOSI),         //output mosi
        .miso(MISO),         //input miso
        .sclk(sck),          //output sclk
        .nss(cs),            //output nss
        .reset_n(1'b1)       //input reset_n
    );

Here, the clock signal is the output from the PLL instance. Working with these IP is described both in [the tutorial on using Cortex-M3 in FPGAs](https://github.com/verilog-indeed/gowin_fpga_tutorials/tree/main/gowin_empu), and in the blog [Marsohod.org](https://marsohod.org/projects/marsohod3gw-prj/432-gowin-rpll). GPIOs are declared as wire because they are not used in the project. The SPI signals are declared as wire. The microcontroller is embedded inside the FPGA, so it is not necessary to output signals to connect the processor logic and the FPGA logic to the outside. Everything else is connected as in the original article. After declaring constraints and checking bitstream synthesis, implementation, and generation for errors, you can start programming the microcontroller. As in the original article, Gowin's MCU Designer will be used.

<details>
  <summary>Under the spoiler is the full source code for SPI blink from the FPGA side. </summary>
    
    module led(
        input           clk,
        input		rst,
        output reg      led,
        
        output          UART_TX,
    
        output		rxd_flag
    );

    wire				cs;
    wire				sck;
    wire				MOSI;
    wire				MISO;
    
    wire	[7:0]		rxd_out;
    
    //--------------------------------------------
    reg [7:0] txd_dat;
    wire clk_60M;
    //--------------------------------------------
    
    wire pll_out_clk;
    
    //-------------------------------------------
    
    wire [7:0]gpio;
    
    //--------Copy here to design--------
    
    Gowin_EMPU_Top cortexM3_inst(
        .sys_clk(clk_60M), //input sys_clk
        .gpio(gpio[7:0]), //inout [15:0] gpio
        .uart0_rxd(1'b1), //input uart0_rxd
        .uart0_txd(UART_TX), //output uart0_txd
        .mosi(MOSI), //output mosi
        .miso(MISO), //input miso
        .sclk(sck), //output sclk
        .nss(cs), //output nss
        .reset_n(1'b1) //input reset_n
    );
    
    //--------Copy end-------------------
    
    always@(posedge rxd_flag or negedge rst)begin
        if(!rst)
            txd_dat <= 8'b11000011;
	else
        begin
            txd_dat <= rxd_out + 1'b1; //отправить данные +1 отправителю
        end
    end
    
    always@(posedge rxd_flag or negedge rst)begin
        if(!rst)
            led<=1'b0;
        else if(rxd_out<8'h80)
        begin
            led<=1'b1;
        end
        else
        begin
            led<=1'b0;
        end
    end
    
    //--------Copy here to design--------
    
    Gowin_PLLVR1 your_instance_name(
        .clkout(clk_60M), //output clkout
        .clkin(clk) //input clkin
    );
    
    //--------Copy end-------------------
    
    spi_slaver spi_slaver1(
        .clk(clk_60M), // clk_30M
        .rst(rst),
        .cs(cs),
        .sck(sck),
        .MOSI(MOSI),
        .MISO(MISO),
        .rxd_out(rxd_out),
        .txd_data(txd_dat),
        .rxd_flag(rxd_flag)
    );
    
    endmodule
</details>
