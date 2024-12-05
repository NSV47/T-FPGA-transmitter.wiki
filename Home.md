# Sine generator and shortwave radio transmitter
![20241201_183933](https://github.com/user-attachments/assets/da7a3b5b-a8a5-4cc0-9363-f5becb10b695)
This article describes a method for generating a sinusoidal signal on an FPGA through the use of ROM memory. And a real example of using this generator for an RTTY shortwave radio transmitter (Radioteletype. - Ed.). A method for transmitting the frequency value from the microcontroller to the FPGA via SPI (English Serial Peripheral Interface, SPI bus — serial peripheral interface, SPI bus - Ed.) will be described. The LilyGO T-FPGA debugging board is used, which includes the GW1NSR-LV4CQN48PC6/I5 FPGA and the ESP32-S3 microcontroller, a DAC904-based DAC, the GOWIN FPGA Designer ide, Visual Studio Code with the PlatformIO extension and matlab 2020.

## Sine Generator
When implementing this generator, you can build on this [article](https://programmersought.com/article/97073878178/) (the link works every other time. It doesn't open from a work computer, but it opens from a home computer. - Editor's note.). The [Marsohod blog](https://marsohod.org/) can be of great help in mastering the GOWIN FPGA. As a source project for FPGAs, you can use the [example](https://github.com/Xinyuan-LilyGO/T-FPGA/tree/main/example/FPGA/led) for T-FPGA. But you need to pay attention to the Constraints file. In this example, the clk signal is connected to the button (46 number in the diagram). To work from quartz, you need to connect to number 45. All this is available in the [diagrams](https://github.com/Xinyuan-LilyGO/T-FPGA/tree/main/schematic):

![2024-12-03_13-12-28](https://github.com/user-attachments/assets/d61a0fc5-c10e-42cd-b4be-d6597608d52a)


    //Copyright (C)2014-2021 Gowin Semiconductor Corporation.
    //All rights reserved.
    //File Title: Physical Constraints file
    //GOWIN Version: 1.9.8.01
    //Part Number: GW1NSR-LV4CQN48PC6/I5
    //Device: GW1NSR-4C
    //Created Time: Tue 02 21 14:47:43 2023

    IO_LOC "clk" 45; // это выход кварца 27 МГц
    IO_PORT "clk" IO_TYPE=LVCMOS33 PULL_MODE=UP;

To create a ROM memory, you need to open the tools -> IP Core Generator menu or click the icon on the toolbar. Next, open Memory -> Block Memory -> pROM.

![ca0e387f1277e99499e6c92ac7ab3c03](https://github.com/user-attachments/assets/897d7122-415b-4649-9592-cee532c6216a)

Double-clicking on pROM opens a dialog box. The necessary parameters are specified in the window. The example uses 4096 12-bit samples (the DAC904 DAC is 14-bit and it is better to use 14-bit samples for it. - Editor's note.). 

![f2053f4190b5db692dd894b5151aa504](https://github.com/user-attachments/assets/c7c5c735-ed31-4302-ba49-26b1b4e6a246)

## The procedure for generating a sinusoidal signal in matlab

It is worth focusing on the Memory Initialization File separately. There are many ways to generate a .mi file. It is described in detail in Chapter 7 of [UG285E](https://cdn.gowinsemi.com.cn/UG285E.pdf). Here it is suggested to follow the path of generating a file in matlab, and then bring it to the required form using a python script.

In matlab, you need to open a script containing the code:

    clear
    clc
    n = 0:4095;
    yn = sin(2*pi/4096*n);
    yn = round((yn+1)*2047); 
    plot(n,yn);
    fid = fopen('C:\work\rom_test_3.coe','wt');
    fprintf(fid,'#File_format=Hex,\n#Address_depth=4096,\n#Data_width=12,');
    for i = 1 : 4096
        if mod(i-1,1) == 0
            fprintf(fid,'\n');
        end
        fprintf(fid,'%03X,',yn(i));
    end

When you run this script, a graph will be built and a .coe coefficient file will appear in the specified directory.

![2024-12-02_11-54-21](https://github.com/user-attachments/assets/cd351e09-9d51-4850-baff-487909a076bb)

To use the coefficient file as a Memory Initialization File for pROM GOWIN, you need to get rid of the commas at the end of each line. To do this, you can use a python script:

    import os
    import sys

    res = ''

    if len(sys.argv)<2 :
	print("Not enough arguments, need file with data name param")
    filename = sys.argv[1]
    print(filename)

    def read_txt_file(filename):
        output = ""  # инициализация
        with open(filename, 'r') as f:
            for line in f:
                output = output + line.replace(',\n', '\n') # strip() # rstrip(",\n")
        f.close()
    return output
    
    def write_txt_file(input):
        with open('1.mi', 'w') as file:
            file.write(input)  # перезапись файла
    
    res = read_txt_file(filename)
    write_txt_file(res)

If the python script is in the same directory as the coefficient file generated in matlab and write on the command line `C:\Users\s.novikov\Documents\work\271124 >python3 probe1.py rom_test_3.coe` , then the file 1.mi will appear in the working directory. You only need to manually delete the comma at the very end of the file:

![2024-12-02_12-01-08](https://github.com/user-attachments/assets/79329c57-9a8b-4633-b433-dcace6cb36fc)

The file is now ready to be used as a Memory Initialization File in the IP Customization pROM ide GOWIN FPGA Designer dialog box. GOWIN FPGA Designer will suggest adding the generated files to the current project. It remains only to agree:

![2024-12-02_12-17-01](https://github.com/user-attachments/assets/32947279-87ad-4710-931d-97ba4d525c6d)

Let's go back to the sine generator. Let's create another IP:

    module dds_addr (clk, rst_n, addr_out, strobe, FWORD);
        input clk, rst_n;          // Resetting the system clock
        output [11: 0] addr_out;    // The output address corresponding to the data in the ROM
        output strobe;
        parameter N = 32;
        parameter PWORD = 2048;     // Phase control word (x/360) * 256
        input [31:0] FWORD;
    //    parameter FWORD = 159072862;  // слово управления частотой F_out = B * (F_clk / 2 ** 32), fword = B 5KHZ // 858994
        reg [N-1: 0] addr;         // 32-bit battery
    
        reg strobe_r;
        always @ (posedge clk or negedge rst_n)
        begin
            if (!rst_n)
            begin
                addr <= 0;  
            end
        else
        begin
            //Each word size outputs an address, if the word control frequency is 2, then the output of the address counter is 0, 2, 4...
            addr <= addr + FWORD;
            if (addr[N-1:N-12] + PWORD == 12'hc00) begin
                strobe_r <= 1'b1;
            end
            else begin
                strobe_r <= 1'b0;
            end
        end     
        end 
        //Assign the top eight bits of the battery address to the output address (ROM address
        assign addr_out = addr[N-1:N-12] + PWORD;

        assign strobe = strobe_r;
    endmodule

This code differs from the original code from the [article](https://programmersought.com/article/97073878178/) (the link works every other time. It doesn't open from a work computer, but it opens from a home computer. - Ed.) by replacing the FWORD parameter with the FORD 32-bit input signal. This is done in order to change the frequency in the shortwave transmitter project. Now these two IP addresses can be included in the module to generate a sinusoidal signal:

    module top(
        input          clk,
        input		   rst,
        output [11: 0] sin,
        output clk_o        // это выход для сигнала тактирования ЦАП
    );

    reg [31:0] fword;
    wire [11: 0] addr_out; // 12-битный адрес, соответствующий данным в ПЗУ
    wire [11: 0] sin_out;

    // --------------Phase-based  module------------------------   
    dds_addr dds_addr_inst (
        .clk(clk),           // input wire clk
        .rst_n(1'b1),        // input wire rst_n
        .addr_out(addr_out), // output wire [7 : 0] addr_out
        .strobe(),
        .FWORD(397682157)
    );  
    //----------------------------------------------------------

    // Waveform Data Module       
    Gowin_pROM rom_inst (
        .dout(sin),   //output [11:0] dout
        .clk(clk),    //input clk
        .oce(),       //input oce
        .ce(1'b1),    //input ce
        .reset(1'b0), //input reset
        .ad(addr_out) //input [11:0] ad
    );

    // assign clk_o = clk; это необходимо раскомментировать при подключении ЦАП к T-FPGA

    endmodule

To look at the generated signal, you can use the Gowin Analyzer Oscilloscope. It is a built-in ide tool for recording samples and viewing waveforms of signals like Altera's SignalTap or Xilinx's ChipScope. You can read more about using this tool on [Marsohod](https://marsohod.org/projects/marsohod3gw-prj/442-gowinao). If you follow all the steps that are written in the article about [Using Gowin Analyzer Oscilloscope in an FPGA project](https://marsohod.org/projects/marsohod3gw-prj/442-gowinao) and open it in Gtkwave as in this [article](https://marsohod.org/projects/marsohod3gw-prj/447-cordic-nco), you will get this image:

![2024-12-02_18-08-23](https://github.com/user-attachments/assets/2e97707e-2fbf-42aa-ae4c-00a10f0f1318)

The image shows a signal with a frequency of 2500 Hz. If you use the formula in the comment on line 8 in the dds_addr module (F_out = B * (F_clk/2**32)) and substitute the value WORD = 397682157, it turns out that F_out = 2500000 Hz. The higher the frequency value of the output signal, the uglier the signal image will look. Because the clocking frequency is only 27 MHz. This will be clearly visible if you increase the frequency and look at the signal. 

## An intermediate experiment. Signal generation on the DAC

For subsequent experiments, a DAC904-based DAC was connected. To add it to the project, you only need an output for the DAC clock signal and uncomment the assign for this output, which is equivalent to the input clock signal. (The DAC is 14-bit, and the signal is generated 12-bit, the lower bits are connected. - Author's note). You will need to make the necessary assignments in the constraints file, for example:

    //Copyright (C)2014-2021 Gowin Semiconductor Corporation.
    //All rights reserved. 
    //File Title: Physical Constraints file
    //GOWIN Version: 1.9.8.01
    //Part Number: GW1NSR-LV4CQN48PC6/I5
    //Device: GW1NSR-4C
    //Created Time: Tue 02 21 14:47:43 2023

    IO_LOC "clk" 45;
    IO_PORT "clk" IO_TYPE=LVCMOS33 PULL_MODE=UP;

    IO_LOC "clk_o" 29; // 23
    IO_PORT "clk_o" IO_TYPE=LVCMOS33 PULL_MODE=UP;

    IO_LOC "sin[0]" 20;
    IO_PORT "sin[0]" IO_TYPE=LVCMOS33 PULL_MODE=NONE;

    IO_LOC "sin[1]" 21;
    IO_PORT "sin[1]" IO_TYPE=LVCMOS33 PULL_MODE=NONE;

    IO_LOC "sin[2]" 18;
    IO_PORT "sin[2]" IO_TYPE=LVCMOS33 PULL_MODE=NONE;

    IO_LOC "sin[3]" 19;
    IO_PORT "sin[3]" IO_TYPE=LVCMOS33 PULL_MODE=NONE;

    IO_LOC "sin[4]" 16;
    IO_PORT "sin[4]" IO_TYPE=LVCMOS33 PULL_MODE=NONE;

    IO_LOC "sin[5]" 17;
    IO_PORT "sin[5]" IO_TYPE=LVCMOS33 PULL_MODE=NONE;

    IO_LOC "sin[6]" 13;
    IO_PORT "sin[6]" IO_TYPE=LVCMOS33 PULL_MODE=NONE;

    IO_LOC "sin[7]" 14;
    IO_PORT "sin[7]" IO_TYPE=LVCMOS33 PULL_MODE=NONE;

    IO_LOC "sin[8]" 34;
    IO_PORT "sin[8]" IO_TYPE=LVCMOS33 PULL_MODE=NONE;

    IO_LOC "sin[9]" 35;
    IO_PORT "sin[9]" IO_TYPE=LVCMOS33 PULL_MODE=NONE;

    IO_LOC "sin[10]" 31;
    IO_PORT "sin[10]" IO_TYPE=LVCMOS33 PULL_MODE=NONE;

    IO_LOC "sin[11]" 32;
    IO_PORT "sin[11]" IO_TYPE=LVCMOS33 PULL_MODE=NONE;

In the experiments, a [debugging board](https://aliexpress.ru/item/1005005530113623.html?spm=a2g2w.orderdetail.0.0.f51a4aa6T5qngu&sku_id=12000033430156346) was used as a DAC. It was powered by T-FPGA (the cover photo shows two purple wires that are connected to a 3.3V T-FPGA comb. - Author's note). 

![5b33f90b9598fe8b9395ca6f95a785b7](https://github.com/user-attachments/assets/f40e05e6-4553-417b-9fec-f177d1c05d51)

This DAC on the debugging board allows the connection of power and 3.3 V logic. To change the voltage on the I/O pins of the FPGA, you can use the LiLyGO [example](https://github.com/Xinyuan-LilyGO/T-FPGA/blob/main/example/ESP32-S3/turn_on_power/Factory.ino). When cloning the repository for automatic configuration of PlatformIO, you need to change the version of the library "arduino-esp32" to 2.0.6, otherwise the project was not configured automatically. `platform_packages = framework-arduinoespressif32@https://github.com/espressif/arduino-esp32.git#2.0.6`

To use the voltage on the 3.3 V FPGA I/O, it is necessary to change the parameters that are passed to the setALDO3Voltage() and setALDO4Voltage() methods to 3300:

    #include "Arduino.h"
    #include "Wire.h"
    #include "XPowersLib.h" //https://github.com/lewisxhe/XPowersLib
    #include "pins_config.h"

    XPowersAXP2101 PMU;

    void led_task(void *param);

    void setup()
    {
        Serial.begin(115200);
        Serial.println("Hello T-FPGA-CORE");
        xTaskCreatePinnedToCore(led_task, "led_task", 1024, NULL, 1, NULL, 1);

        bool result = PMU.begin(Wire, AXP2101_SLAVE_ADDRESS, PIN_IIC_SDA, PIN_IIC_SCL);

        if (result == false) {
            Serial.println("PMU is not online...");
            while (1)
                delay(50);
        }

        PMU.setDC4Voltage(1200);   // Here is the FPGA core voltage. Careful review of the manual is required before modification.
        PMU.setALDO1Voltage(3300); // BANK0 area voltage
        PMU.setALDO2Voltage(3300); // BANK1 area voltage
        PMU.setALDO3Voltage(3300); // BANK2 area voltage
        PMU.setALDO4Voltage(3300); // BANK3 area voltage

        PMU.enableALDO1();
        PMU.enableALDO2();
        PMU.enableALDO3();
        PMU.enableALDO4();
    }

    void loop()
    {
        PMU.setChargingLedMode(XPOWERS_CHG_LED_ON);
        delay(20);
        PMU.setChargingLedMode(XPOWERS_CHG_LED_OFF);
        delay(random(300, 980));
    }

    void led_task(void *param)
    {
        pinMode(PIN_LED, OUTPUT);
        while (true) {
            digitalWrite(PIN_LED, 1);
            delay(20);
            digitalWrite(PIN_LED, 0);
            delay(random(300, 980));
        }
    }

With this source code, you need to program the ESP32-S3 before connecting the DAC.

The high-frequency output of the DAC used is 50 ohms, so you will not be able to view it with a conventional oscilloscope probe. With the help of a special probe, you can see such a signal at the output:

![0a0733aede8796dc4a2f01799aa00941](https://github.com/user-attachments/assets/ce8cfaa8-62e3-45fd-a281-d709352a174f)

The image shows the signal at the high-frequency output of the DAC. FWORD = 397682157. To change the frequency, a different value must be passed to the dds_addr_inst module (connected in the top module. - Author's note). For example, a frequency of 5 MHz is required at the output. From the formula F_out = B * (F_clk/2**32), it is necessary to deduce the unknown B = F_out * (2**32/F_clk). 5000000 * 4294967296 / 27000000 = 795364314. We will specify this value in the connected instance: 

    // ... this is a piece of code from the top module
    // --------------Phase-based  module------------------------   
    dds_addr dds_addr_inst (
        .clk(clk),           // input wire clk
        .rst_n(1'b1),        // input wire rst_n
        .addr_out(addr_out), // output wire [7 : 0] addr_out
        .strobe(),
        .FWORD(795364314)
    );  
    //----------------------------------------------------------
    // ...

And we will get this signal:

![92849d15e4ec319dd1ec6f20ca696f35](https://github.com/user-attachments/assets/ea869a8d-5846-4b31-8a68-a799600a4407)

The signal at the high-frequency output of the DAC. FWORD = 795364314. The signal is no longer so "beautiful", but its frequency is 5 MHz. Further increasing the frequency makes the image even more unattractive:

![1f4faa38da6508bdf25ba21423df2cc3](https://github.com/user-attachments/assets/16c4309f-63f3-4bbe-ba90-e4ad928ec575)

The signal at the high-frequency output of the DAC. FWORD = 1590728628. And reducing the frequency again leads to beautiful pictures:

![78803b441cbd98d4db3f78b0534bba43](https://github.com/user-attachments/assets/959fd0a7-7e75-4e72-8152-042eb19f905d)

The signal at the high-frequency output of the DAC. FWORD = 198841078

It turns out that by changing the FWORD value, you can control the frequency. The signal is clearly audible in the [receiver](https://marsohod.org/projects/marsohod2/331-sdr-radio), which stands next to the table, despite the poor signal images on the oscilloscope.

## A shortwave radio transmitter based on the described sine generator.

To control the frequency, you can use the ESP32-S3 microcontroller on a T-FPGA board. You can use [this source code](https://github.com/stefanolande/RTTY-AD9850/tree/master) to create a transmitter. In this project, the frequency of the hardware DDS signal generator is changed. To make a transmitter based on the generator described in this article, it is necessary to read the FWORD value and transmit it to the FPGA. There are examples in the T-FPGA repository for ESP32-S3 and FPGA in which the flashing of an LED connected to an FPGA is controlled from a microcontroller. An 8-bit value is transmitted from the ESP32 to the FPGA via SPI, depending on which LED is either turned on or off.

In the case of controlling the frequency of the generator from this article, it is necessary to transmit a 32-bit value. Therefore, it is proposed to split the 32-bit value calculated on ESP32-S3 into 4 parts of 8 bits, transfer them via SPI to the FPGA, and then collect and send to dds_addr_inst. 

By analogy with the [source code](https://github.com/stefanolande/RTTY-AD9850/tree/master), the `send_frequency(uint32_t &freq)` function was created:

    void send_frequency(uint32_t &freq){
        uint32_t fword;
        uint64_t tmp;
        tmp = (uint64_t)freq*(uint64_t)4294967296;
        fword = tmp / (uint32_t)27000000;

        uint8_t buff[4];

        buff[0] = fword       & 0xff;
        buff[1] = fword >>  8 & 0xff;
        buff[2] = fword >> 16 & 0xff;
        buff[3] = fword >> 24 & 0xff; // старший

        fpga_spi_blink(true);

        for(uint8_t i=0;i<4;++i){
            digitalWrite(PIN_FPGA_CS, 0);
            SPI.beginTransaction(SPISettings(1000000, SPI_MSBFIRST, SPI_MODE3));
            uint8_t fpga_output = SPI.transfer(buff[i]);
            SPI.endTransaction();
            digitalWrite(PIN_FPGA_CS, 1);
        }
    }

On line 14, the value 0x01 is passed to synchronize the parcel. Then a small state machine can be used to receive the parcel on the FPGA side:

    always@(posedge clk)begin
        if(ready_fword == 1'b1)  // если приняли все 4 части
            fword_valid = fword; // переписываем в регистр конечный результат
    end

    reg [3:0] state_reg;
    always@(posedge rxd_flag or negedge rst)begin
        if(!rst)
            led<=1'b0;
        else if(rxd_out==8'h01) // значение 0x01 для синхронизации посылки
            begin
                ready_fword <= 1'b0;
                state_reg <= 0;
                fword <= 0;
            end
        else
            begin
                case(state_reg)
                    4'd0: begin
                        fword <= fword + rxd_out;
                        state_reg <= 1;
                    end

                    4'd1: begin
                        fword <= fword + (rxd_out << 8);
                        state_reg <= 2;
                    end

                    4'd2: begin
                        fword <= fword + (rxd_out << 16);
                        state_reg <= 3;
                    end

                    4'd3: begin
                        fword <= fword + (rxd_out << 24);
                        state_reg <= 0;
                        ready_fword <= 1'b1;
                    end

                    default: begin
                        fword <= 0;
                        state_reg <= 0;
                        ready_fword <= 1'b0;
                    end
                endcase
            end
    end

The entire source code of the project is available on [GitHub](https://github.com/NSV47/T-FPGA-transmitter/tree/master). When programming the ESP 32, there is sometimes a need to re-program the FPGA. Now, if you connect a 50-ohm antenna (antennas for HF reach 160 meters in size. Even an ordinary telescopic antenna, which can not even be extended, is suitable for the experiment on the table. - Author's note) to the high-frequency DAC connector and put a radio receiver on the table next to the transmitter, then a [specific RTTY sound](https://disk.yandex.ru/showcaptcha?cc=1&mt=DBB8A959E5AF1D96FCEADB518A4943D1290A82747EB8A6A236BA671E6920B677F6BAE3D3D8ADDDCED09161E34D2DA70CF9F971711A15443F76E3027635900F74A73746BCF011E7B3A5ED2854E24A5187170A54B343C472A8FB8B6F0E0AB0E99C7E24A29F44B0499357CF16C76873C7442CC0343D138905322CD5794DE0466A771B567620A21CD96BE878159288C2137DE8364B17E1D200A16BCD2D864859CA6155C2F6F94DCA4848C4C35F5697E7C7A27FCF656C7B5656B4F6F4F26845A9227F5621B0AB074571F2FE77355D124CB1A7B17AC8FDDAE81E02A4200793B6&retpath=aHR0cHM6Ly9kaXNrLnlhbmRleC5ydS9kL2JMNUFDQy1vWThibThnPw%2C%2C_885df95be7fe2901d4f67463c3d4e2ee&t=2/1733233170/6719f95cc07cd4905a4f416efb57609b&u=5634844655808999094&s=3de20a72adc1114befbdb836717fdd43) will be heard in the speaker. To decode RTTY, you can use the MultiPSK program:

![4e129448252e6d710cf9188335dd1a25](https://github.com/user-attachments/assets/e443218d-5171-4d09-9988-7c4e91cbe17e)

That's all. Such a sine generator was used on the Xilinx FPGA to debug the software, which was responsible for transmitting the received test signal to the computer by a radio frequency chip. To understand that the chip is configured correctly and works correctly for reception, it was necessary to visualize the signal that it received. And to do this, it had to be transferred to a computer. And when it was unclear what exactly was not working - the receiving chip or the data transmission channel, the sine generator helped a lot, because it was used as a known working signal source. The sine generator was also very useful when debugging the data transfer channel from the Xilinx FPGA via a USB-to-FIFO chip to a computer. Having a known working signal generator, it is possible to state with high probability whether the data transmission channel is working or not. This time, the generator helped with the transmission of information in the HF band. I would like to add that in this way it is easily possible to implement the transmission of Morse code, FT8 and many other types of signals and modulations. Moreover, having an amateur radio call sign, a high-quality antenna, an amplifier and a filter that removes parasitic (second, third, etc.) harmonics and a mirror channel, you can transmit your signal over very significant distances, mainly at night, but that's another story.

Thank you.

S. N.