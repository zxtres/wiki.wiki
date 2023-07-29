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

## Use OpenOCD program

### Windows 

Download version [OpenOCD_0.10.0-11-20190118](https://github.com/ilg-archived/openocd/releases/download/v0.10.0-11-20190118/gnu-mcu-eclipse-openocd-0.10.0-11-20190118-1134-win32.zip). 
To program the "tld_test_placa_a100t.bit" bit file with USB-Blaster programmer you need to use the next command line:

(run in \bin directory)

```openocd -f altera-usb-blaster.cfg -f xilinx-xc7.cfg -c "init; pld load 0 tld_test_placa_a100t.bit; shutdown"```

Note: Download all necessary files [here](https://github.com/zxtres/Wiki_ZXTres/tree/main/Files/OpenOCD_0.10.0-11)

To Save the "tld_test_placa_a100t.bin" file in the SPI flash of the Artix7a100, use this command line:

```openocd -f altera-usb-blaster.cfg -f xilinx-xc7.cfg -f jtagspi.cfg -c "init; pld load 0 bscan_spi_xc7a100t.bit; jtagspi_program tld_test_placa_a100t.bin 0x00000; fpga_program; shutdown"```



### Linux


## Use OpenFPGALoader program
