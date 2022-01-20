# How communication works?
The device includes an USB to UART module (a ch341 IC) and all the info between device 
and computer is encoded as plain text.

If you are using GNU/Linux you can look attached file to device with `dmesg`:

[[images/dmesg_status.png|Manufacturer product info]]

Otherwise, if you are using Windows, you'll have to install ch341 drivers and look for
assigned COM port.

The info transmitted and received over serial has common syntax. There are two types of
data:

1) **Commands**: instructions that computer sends to device for setting values.
                 Syntax: `[A-Z][0-9]*\r?\n`.

2) **Status**: a line containing current values of device. Syntax: `([0-9]+A)+` (A separated values).

Examples of commands:
```
M20\r\n
V0500\r\n
Q\r\n

```

Examples of status:
```
0000A0000A0000A0A023A0A0A0500A5000A1200A0050A10000A0A00A00A00A0A
0000A0000A0000A0A023A0A0A
0000A0000A0000A0A023A0A0A1200A0050A10000A0A00A00A00A0A
```

# Is it working?
It's only tested over DC580 device.

[[images/product_info.jpg|Manufacturer product info]]

# Vendor's provided software
FNIRSI provides a Windows software in the following link: [Mediafire link](https://www.mediafire.com/file/81wp3r44mxh8yqx/FNIRSI_DC580_PC_Software.zip). This software is developed with .NET framework.
