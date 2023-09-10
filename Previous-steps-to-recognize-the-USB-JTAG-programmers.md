## Windows: For Altera USB-Blaster, how to install the original Altera USB-Blaster Driver

The windows driver is here: --> https://www.terasic.com.tw/wiki/images/3/3d/Usb_blaster_q16.1.zip

Follow this instructions to install the Altera USB-Blaster driver in windows:

https://www.terasic.com.tw/wiki/Altera_USB_Blaster_Driver_Installation_Instructions


## Windows: How to install and change the LibUSbK driver (It allows recover the driver easily)

I use the utility USB Driver Tool, you can download from https://visualgdb.com/UsbDriverTool/  The last version is here --> https://sysprogs.com/getfile/1372/UsbDriverTool-2.1.exe
In case you use the FT2232H JTAG programmer, you will see the "USB Serial Converter A" with VID 0403 and VPI 6010. With FT232H is similar and with USB-Blaster you will see "Altera USB Blaster"

![alt text](https://github.com/benitoss/ColorLight_FPGA_boards/blob/main/images/USB_Driver_Tool_1.jpg)

So, You have to press right mouse button over it and select " Install Libusb-WinUSB"

![alt text](https://github.com/benitoss/ColorLight_FPGA_boards/blob/main/images/USB_Driver_Tool_2.jpg)

You will see in the line of "USB Serial Converter A"  in parenthesis Libusb-WinUSB. Now, You have the drivers already installed

![alt text](https://github.com/benitoss/ColorLight_FPGA_boards/blob/main/images/USB_Driver_Tool_3.jpg)

If you want to revert the original driver of the FT2232H in order to use with Xilinx ISE or Vivado IDE , you only has to press right button over "USB Serial Converter A" again and select "Restore default driver", the driver will be restored to the original.

![alt text](https://github.com/benitoss/ColorLight_FPGA_boards/blob/main/images/USB_Driver_Tool_4.jpg)

And you will see the original state with the device name without nothing in parenthesis . Now the board has recovered the original Xilinx sriver and I can use it in ISE and Vivado Xilinx IDEs 

In this way you can use the FT2232H JTAG programmer with any board  
The way to install the driver is equivalent for FT232H or USB-Blaster programmers

## Linux: How to install new UDEV Rules

By default, users have no access to converters. A rule file ([99-openfpgaloader.rules](https://github.com/trabucayre/openFPGALoader/blob/master/99-openfpgaloader.rules)) for udev is provided in OpenFPGALoader repository. These rules set access right and group (plugdev) when a converter is plugged.

```sudo cp 99-openfpgaloader.rules /etc/udev/rules.d/```

```udevadm control --reload-rules && sudo udevadm trigger # force udev to take new rule```

```usermod -a $USER -G plugdev # add user to plugdev group```

After that you need to unplug and replug your device.