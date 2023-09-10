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

## Connect the cable from JTAG programmer to the FPGA board

You can see how to connect the JTAG programmers in this [page](https://github.com/zxtres/Wiki_ZXTres/wiki/JTAG-Conections-for-FPGA-Programmers) 


## Previous steps to recognize the JTAG USB programmers

This step is mandatory for the programmers to be recognized by the OS (Linux or Windows)
 
Please go to this [page](https://github.com/zxtres/Wiki_ZXTres/wiki/Previous-steps-to-recognize-the-USB-JTAG-programmers)

## Use OpenOCD program

Be sure you follow the previous steps explained in this [page](https://github.com/zxtres/Wiki_ZXTres/wiki/Previous-steps-to-recognize-the-USB-JTAG-programmers)

### Windows Users

Download version [OpenOCD_0.10.0-11-20190118](https://github.com/ilg-archived/openocd/releases/download/v0.10.0-11-20190118/gnu-mcu-eclipse-openocd-0.10.0-11-20190118-1134-win32.zip). Install and go to the bin folder.

### Linux Users

Install version OpenOCD_0.10.0-11-20190118 from [here](https://github.com/ilg-archived/openocd/releases/tag/v0.10.0-11-20190118) and go to bin folder.

### Common in Windows and Linux

Important: Download all necessary files [here](https://github.com/zxtres/Wiki_ZXTres/tree/main/Files/OpenOCD_0.10.0-11), the [recovery_aXXX.bit](https://github.com/zxtres/cores/tree/main/recovery) file asociated to your ZXTres version, and copy everything to the bin folder.

If you are unbricking the ZXTres be sure you have copied the SPI Flash image FLASH.ZX3 file in the root of your SD card.

To program the "recovery_aXXX.bit" bit file in your ZXTres+(X7a100t) with **USB-Blaster programmer** you need to use the next command line (run in \bin folder):

```openocd -f altera-usb-blaster.cfg -f xilinx-xc7.cfg -c "init; pld load 0 recovery_aXXX.bit; shutdown"```

<!---

**Important Note:** The next option is not working because the SPI Flash of ZXTres uses 4-byte addresses commands and OpenOCD only handles SPI Flash with 3-byte addresses commands.

To save the "FLASH-ZX3.bin" file in the SPI flash of the Artix7a100t ("bscan_spi_xc7a100t.bit" is for A100 for other models select your FPGA version), use this command line:

```openocd -f altera-usb-blaster.cfg -f xilinx-xc7.cfg -f jtagspi.cfg -c "init; pld load 0 bscan_spi_xc7a100t.bit; jtagspi_program FLASH-ZX3.bin 0x00000; fpga_program; shutdown"```

or 

```openocd -f altera-usb-blaster.cfg -f xilinx-xc7.cfg -f jtagspi.cfg -c "init; jtagspi_init 0 bscan_spi_xc7a100t.bit; jtagspi_program FLASH-ZX3.bin 0x00000; exit"```

--->


Note: If you use FT2232H or FT232H programmer replace in the command line "altera-usb-blaster.cfg" with "FT2232H_FT232H.cfg".

After programming the FPGA with the recovery bitfile follow to the next page to save the total content of your SPI Flash image FLASH.ZX3 in the SPI Flash memory -->
https://github.com/zxtres/wiki/wiki/How-to-create-a-backup-of-your-own-SPI-Flash


## Use OpenFPGALoader program

Be sure you follow the previous steps explained in this [page](https://github.com/zxtres/Wiki_ZXTres/wiki/Previous-steps-to-recognize-the-USB-JTAG-programmers)

### Windows users

Download the binary file of the version 0.10 already compiled [here](https://github.com/zxtres/Wiki_ZXTres/raw/main/Files/OpenFPGALoader_0.10.0.zip)

### Linux users

Install OpenFPGALoader program form [here](https://github.com/trabucayre/openFPGALoader)

### Common in Windows and Linux

First , we are going to check that the FPGA is recognized. Type:

```openFPGALoader -c usb-blaster --detect``` 

If everything is OK, you should see this capture for a Artix7 100 or ZXTres++ 

<img src="https://github.com/zxtres/wiki/blob/main/pictures/OpenFPGALoader_FPGA_detection.JPG" alt="OpenFPGALoader FPGA detection">

If you are unbricking the ZXTres be sure you have copied the SPI Flash image FLASH.ZX3 file in the root of your SD card.

Download the [recovery_aXXX.bit](https://github.com/zxtres/cores/tree/main/recovery) file associated to your ZXTres version and copy it to the OpenFpgaLoader folder.

To program the "recovery_aXXX.bit" bit file with **USB-Blaster programmer** you need to use the next command line:

```openFPGALoader -c usb-blaster recovery_aXXX.bit```

To program the "recovery.bit" bit file with **FT232 programmer** you need to use the next command line:

```openFPGALoader -c ft232 recovery_aXXX.bit```

After programming the FPGA with the recovery bitfile follow to the next page to save the total content of your SPI Flash image FLASH.ZX3 in the SPI Flash memory -->
https://github.com/zxtres/wiki/wiki/How-to-create-a-backup-of-your-own-SPI-Flash
