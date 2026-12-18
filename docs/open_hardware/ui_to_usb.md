---
icon: fontawesome/brands/usb
---
# :fontawesome-brands-usb: ui_to_usb

[:material-google-spreadsheet: Schematic](https://github.com/betz-engineering/ui_to_usb/blob/main/pics/ui_to_usb.pdf){ .md-button }
[:material-layers-triple-outline: Design files](https://github.com/betz-engineering/ui_to_usb){ .md-button }
[:material-file: 3D model](pics/ui_to_usb.step.zip){ .md-button }
[:fontawesome-solid-microchip: Firmware](https://github.com/betz-engineering/ui_to_usb_firmware/){ .md-button }
[:simple-python: Software](https://github.com/betz-engineering/py_ui_board/){ .md-button }


A USB to PMOD interface. Specifically designed as an add-on for [ui_board_1u](ui_board_1u.md).

![Photo of ui_to_usb attached to ui_board_1u](pics/ui_to_usb_installed.jpg)

The board was designed to easily add a front-panel user interface to embedded Linux systems such as Raspberry Pis, or Zynq FPGAs. However, as it is fully programmable, it can be used as a general purpose interface block to add PMOD extension boards to USB capable hosts.

Beyond embedded systems, ui_to_usb also simplifies PC-based user interface development, making it ideal for prototyping and testing UI code directly on a desktop or laptop.

![Photo of ui_to_usb](pics/ui_to_usb_photo.jpg)

## Firmware

The board is fully bus-powered and features a CH32V203 RISC-V based microcontroller. Its toolchain is open-source and thanks to platform.io support, the firmware can be built and uploaded to the chip with a single command.

The firmware features:

  * Support for the original ui_board and the newer ui_board_1u
  * Reading the encoder and buttons at very high rates without putting any CPU load on the host PC
  * Each board has a unique serial number in its USB descriptor, so multiple devices can be connected and identified on the host PC
  * Built-in USB bootloader, no additional programming cable is necessary for firmware updates
  * The host PC can control the extension port pins as 3.3 V GPIOs
  * Fully featured I2C controller on 2 pins of the extension port (external pullups need to be added)

## Python support

Python support is provided as part of the [py_ui_board](https://github.com/betz-engineering/py_ui_board/) library.

![Running the py_ui_board demo on the original ui_board hardware](pics/py_ui_board.jpg)

It features:

  * Display initialization, anti-aliased drawing and font support
  * Controlling the onboard LEDs
  * Reading the rotary encoder position and button events
  * Negligible CPU usage, as the fast encoder polling happens on the microcontroller
  * An easy way to build menu based user-interfaces with epics `softioc` integration


## Buying it
<span class="shop-ui-button" data-product="ui_to_usb_rev1"></span>

You can use the checkout button above to order this PCB directly from me. If I'm out of stock, please contact me by mail and I will organize a new manufacturing run (with a lead time of around 3 weeks).

The PCBs will be shipped ✉️ within a day or two from Switzerland.
Please make sure to select the correct shipping charge during checkout.
Within Switzerland is free 😎.

Here's what's included

  * Fully assembled, programmed and tested ui_to_usb_rev_1
  * 2x nylon standoffs for mounting on ui_board_1u (M2.5, l = 12 mm)


<script src="inventory.js"></script>
