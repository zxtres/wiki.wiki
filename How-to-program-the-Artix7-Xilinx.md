## JTAG Programmers

Because the ZXTres do not include a JTAG programmer, you will need an external JTAG programmer.

The recommended JTAG programmers are:
1) FT2232H  from here --> https://www.aliexpress.com/item/1005002448969402.html
2) FT232H  from here -->  https://www.aliexpress.com/item/33052982174.html
3) USB-Blaster from here --> https://www.aliexpress.us/item/3256802725775256.html

I have a FT2232H programmer as the first recommended option:

<img src="https://github.com/benitoss/ColorLight_FPGA_boards/blob/main/images/ft2232h_1.png" alt="FT2322H Board" width="450" height="342">

In order to convert the FT2232H to a Digilent Cable programmer compatible with Vivado you have to modify the EPROM of the board.
The mod is based in change the content of its EPROM , here you have the instructions  -->  https://gist.github.com/rikka0w0/24b58b54473227502fa0334bbe75c3c1

if you acquire the FT232H the mod to convert in Digilent HS2 Cable compatible with Vivado is --> https://github.com/erd0spy/ft232h_to_digilent_fpga_programmer
And here you have the other possible configurations for the FT232H board, as a STM1 for example --> https://github.com/vanbwodonk/ft2232hl-jtag-clone/tree/main/eeprom_binary

**How to install and change the LibUSbK driver (Alternative Method to Zadig. It allows recover the driver easily)**

I use the utility USB Driver Tool, you can download from https://visualgdb.com/UsbDriverTool/  The last version is here --> https://sysprogs.com/getfile/1372/UsbDriverTool-2.1.exe
In case you use the FT2232H JTAG programmer, you will see the "USB Serial Converter A" with VID 0403 and VPI 6010. With FT232H is similar and with USB-Blaster you will see "Altera USB Blaster"

![alt text](https://github.com/benitoss/ColorLight_FPGA_boards/blob/main/images/USB_Driver_Tool_1.jpg)

So, You have to press right mouse button over it and select " Install Libusb-WinUSB"

![alt text](https://github.com/benitoss/ColorLight_FPGA_boards/blob/main/images/USB_Driver_Tool_2.jpg)

You will see in the line of "USB Srial Converter A"  in parenthesis Libusb-WinUSB. Now, You have the drivers already installed

![alt text](https://github.com/benitoss/ColorLight_FPGA_boards/blob/main/images/USB_Driver_Tool_3.jpg)

If you want to revert the original driver of the FT2232H in order to use with Xilinx ISE or Vivado IDE , you only has to press right button over "USB Serial Converter A" again and select "Restore default driver", the driver will be restored to the original.

![alt text](https://github.com/benitoss/ColorLight_FPGA_boards/blob/main/images/USB_Driver_Tool_4.jpg)

And you will see the original state with the device name without nothing in parenthesis . Now the board has recovered the original Xilinx sriver and I can use it in ISE and Vivado Xilinx IDEs 

In this way you can use the FT2232H JTAG programmer with any board  
The way to install the driver is equivalent for FT232H or USB-Blaster programmers

# Connections for FT2232H

Here you have the JTAG connections of the FT2232H board to program the board. Note: It is not necessary connect the VCC connector. Do not forget to connect the GND to the board

- ADBUS0 --> TCLK
- ADBUS1 --> TDI
- ADBUS2 --> TDO
- ADBUS3 --> TMS

If you apply the MOD of the EPROM, you will have an USB-UART converter in the Second port "USB Serial Converter B" and you can use as a traditional USB-UART convertor

- CDBUS0 --> TX
- CDBUS1 --> RX

![alt text](https://github.com/benitoss/ColorLight_FPGA_boards/blob/main/images/ft2232h_2.png)

![alt text](https://github.com/benitoss/ColorLight_FPGA_boards/blob/main/images/ft2323h_3.jpg)

# Connections for FT232H

Note: Do not forget to connect the GND to the board

![alt text](https://github.com/benitoss/ColorLight_FPGA_boards/blob/main/images/ft232h_1.png)

![alt text](https://github.com/benitoss/ColorLight_FPGA_boards/blob/main/images/ft232h_2.png)

- ADBUS0 --> TCLK
- ADBUS1 --> TDI
- ADBUS2 --> TDO
- ADBUS3 --> TMS

# Connections for USB-Blaster

The USB-Blaster connector is shown here

![alt text](https://github.com/benitoss/ColorLight_FPGA_boards/blob/main/images/USB-Blaster.jpg)

![alt text](https://github.com/benitoss/ColorLight_FPGA_boards/blob/main/images/jtag_USB_BLASTER.png)


## Use OpenOCD program

### Windows 

Download version [OpenOCD_0.10.0-11-20190118](https://github.com/ilg-archived/openocd/releases/download/v0.10.0-11-20190118/gnu-mcu-eclipse-openocd-0.10.0-11-20190118-1134-win32.zip). 

### Linux


### Common in windows and Linux

To program the "recover-zx3.bit" bit file with USB-Blaster programmer you need to use the next command line:

(run in \bin directory)

```openocd -f altera-usb-blaster.cfg -f xilinx-xc7.cfg -c "init; pld load 0 recover-zx3.bit; shutdown"```

Note: Download all necessary files [here](https://github.com/zxtres/Wiki_ZXTres/tree/main/Files/OpenOCD_0.10.0-11)

To save the "FLASH-ZX3.bin" file in the SPI flash of the Artix7a100, use this command line:

```openocd -f altera-usb-blaster.cfg -f xilinx-xc7.cfg -f jtagspi.cfg -c "init; pld load 0 bscan_spi_xc7a100t.bit; jtagspi_program FLASH-ZX3.bin 0x00000; fpga_program; shutdown"```






## Use OpenFPGALoader program
