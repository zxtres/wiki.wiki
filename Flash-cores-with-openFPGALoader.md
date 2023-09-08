Serves for Artix A35, A100 and A200 models

Change name of core (zxtres_top) accordingly

## **FT2232 programmer**

```
openFPGALoader -b arty_a7_100t --file-type bin zxtres_top.zx3 
openFPGALoader -b arty_a7_100t zxtres_top.bit 
openFPGALoader -b arty_a7_100t zxtres_top.bin
```

## **USB-Blaster programmer** 

```
openFPGALoader -c usb-blaster --file-type bin zxtres_top.zx3 
openFPGALoader -c usb-blaster zxtres_top.bit
openFPGALoader -c usb-blaster zxtres_top.bin
```

## **FT232 programmer**

```
openFPGALoader -c ft232 --file-type bin zxtres_top.zx3 
openFPGALoader -c ft232 zxtres_top.bit
openFPGALoader -c ft232 zxtres_top.bin
```
