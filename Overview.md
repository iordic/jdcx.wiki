# How communication works?
The device includes an USB to UART module (a ch341 IC) and all the info between device 
and computer is encoded as plain text.

If you are using *GNU/Linux* you can look attached file to device with `dmesg`:

[[images/dmesg_status.png|Manufacturer product info]]

Otherwise, if you are using *Windows*, you'll have to install ch341 drivers and look for
assigned **COM** port.

## Is it working?
It's only tested over DC580 device.

[[images/product_info.jpg|Manufacturer product info]]

## Vendor's provided software
FNIRSI provides a Windows software in the following link: [Mediafire link](https://www.mediafire.com/file/81wp3r44mxh8yqx/FNIRSI_DC580_PC_Software.zip). The software is developed with .NET framework.
