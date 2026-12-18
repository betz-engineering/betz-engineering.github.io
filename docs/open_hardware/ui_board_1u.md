---
icon: material/clock-digital
---
# :material-clock-digital: ui_board_1u

[:material-google-spreadsheet: Schematic](https://github.com/betz-engineering/ui_board_1u/blob/main/pics/ui_board_1u.pdf){ .md-button }
[:material-layers-triple-outline: Design files](https://github.com/betz-engineering/ui_board_1u){ .md-button }
[:material-file: 3D model](pics/ui_board_1u.step.zip){ .md-button }
[:simple-python: Software](https://github.com/betz-engineering/py_ui_board/){ .md-button }

A versatile User Interface (UI) for 1U systems

![Photo of ui_board_1u with accessories](pics/ui_board_photo.jpg)

  * 256 x 64 OLED display with 16 grey-scales and high readability
  * Rotary encoder and 2 multi-color status LEDs
  * Proven design. Originated at LBNL and adopted across multiple projects and labs
  * Optimized for 1U chassis. Solves the common problem of fitting a readable display within strict 1U height constraints

## Why it exists
Rack-mount "pizza box" systems often need a simple, reliable way to show status, report errors, and allow basic configuration -- but integrating a front panel UI in a 1U chassis is surprisingly time-consuming.

![Example chassis design integrating the ui_board](pics/ui_board_example.jpg)
/// caption
A real world example of a front panel integrating the ui_board
///

ui_board_1u exists to remove that friction: it is a ready-to-use, open hardware UI module with a proven mechanical footprint, designed specifically for tight 1U height constraints, so engineers can add a professional front panel interface without reinventing the mechanics, display choice, or software from scratch.

## Front panel integration
The board is mounted with 4x M2.5 hexagonal standoffs. It's critical that they are of __8 mm length__, else the mounting surface of the encoder will not be flush with the front panel.

![3D render of the ui_board_1u PCB](pics/ui_mounting2.jpg)
/// caption
Dimensions [mm] of the board outline and the position of the mounting holes
///

Here are the recommended cut-outs for the front panel. Note that the blue filled circles represent the M2.5 standoffs.

![Recommended panel cut-outs](pics/ui_cutouts.svg)
/// caption
Recommended front panel cut-outs [mm]
///

!!! tip
    To improve the appearance of the rectangular cut-out, round the corners (r = 2 mm) and add chamfering on the edges.

Acrylic light-guides are used to integrate the LEDs into the front panel. They provide some flexibility with respect to the thickness of the front panel and make the PCB easier to manufacture. All orders include light-guides for 5 mm holes.

The board was designed to be mounted on a front panel with a thickness from 2 to 4 mm.

![Side view of mounting features](pics/ui_mounting.jpg)
/// caption
Top-down view showing how the ui_board_1u is mounted. The front panel is shown in dark grey, the M2.5 standoffs in red, the LED light-guides in white and the included 3D printed parts in green.
///

!!! info
    A button-cap is included to expose the tactile button to the outside. Note that the button is optional. If it is not required, do not machine the corresponding d5.0 mm hole and do not install the button-cap.

### Front panel designer
The [Front Panel Designer](https://www.frontpanelexpress.com/) software can be used to design and order custom machined panels easily.
For convenience, an example project is provided here as a starting point. Just copy and paste the mounting hole footprint into your own design.

!!! warning
    Remove the outer 4 _legacy_ mounting studs if you plan to use the board in a 1U chassis.

[:material-file: example_panel_1U.fpd](https://github.com/betz-engineering/ui_board_1u/raw/refs/heads/main/cad/example_panel_1U.fpd){ .md-button }

![Example Front Panel Designer File](pics/ui_fp_designer.png)

![PCB mounted on front panel](pics/ui_mounted.jpg)
/// caption
PCB mounted on the example front panel with 3 mm thickness.
///

## :ear: What about the ears? :ear:
The _ears_ or _legacy mounting holes_ are included in Rev: - of the PCB to stay compatible with the footprint of the older `ui_board` design, which was used extensively at LBNL.

On the bright side, these mounting holes make the board 100 % compatible with the `ui_board`. The encoder and LEDs were placed in the same location and the pinout is compatible, allowing LBNL to use this board as a replacement-part for the existing chassis.

On the not-so-bright side, these mounting holes prevent the board to be used within the strict height limitations of a 1U chassis. For this use-case, alternative mounting holes have been provided, reducing the board dimensions to 148 x 30 mm. The ears have been perforated, such that they can be broken off and removed rather easily.

## Pinout
When looking at J1 on the bottom side of the PCB, pin 1 is on the top left and marked by a triangle. Pin 2 is on the top right.

![Pin numbering of J1](pics/ui_pinout.jpg)

The pinout table of J1 is:

| Pin    | IO[^1] | Name      | Comment                                  |
|--------|--------|-----------|------------------------------------------|
| 1      | I      | CS_OLED_N | Chip-select for the SSD1322. Active low  |
| 2      | O      | INT_IO    | Interrupt signal from the MCP23S17       |
| 3      | I      | SDI       | Shared Serial Data Input                 |
| 4      | I      | RES_N     | Shared reset. Active low                 |
| 5      | O      | SDO       | Serial Data Output from the MCP23S17     |
| 6      | I      | CS_IO_N   | Chip-select for the MCP23S17. Active low |
| 7      | I      | SCK       | Shared Serial Clock                      |
| 8      | I      | D_C       | Data / Command selection for the SSD1322 |
| 9, 10  |        | GND       | Common Ground                            |
| 11, 12 |        | VCC       | Supply Voltage, 3.3 V - 12 V, 500 mA     |

[^1]: __I__ = input pin, __O__ = output pin

The PCB is designed to be connected to a PMOD2A host through an __IDC ribbon cable__. These cables provide a 1:1 connection from pin 1 ... N on one side to pin 1 ... N on the other side.

!!! warning
    Because ui_board_1u was designed to be used with a ribbon cable, the J1 port is not 100 % PMOD compatible. The PMOD standard anticipates a column swap (even and odd pin numbers are swapped), which originates from the fact that the PMOD host has the female pin receptacle on the PCB top side while the peripheral has the male pin header on the bottom side.

    What this means in practice is that if you connect the ui_board_1u __directly__ to a PMOD port (without using a ribbon cable), it will have its two columns swapped with respect to the PMOD2A expectation. For the supply pins this doesn't matter. For the data pins it is likely that the PMOD host can accommodate this difference in pinout, especially if it is a FPGA board.

## Extras
  * `D1` can serve as a power LED, which is green and always on as soon as power is applied.
To force the green LED on, use SW4.
  * `J5` is an extension connector which provides 3V3 and 5 outputs of the GPIO extender. Use it to connect extra LEDs, switches or buttons.

## Buying it
<span class="shop-ui-button" data-product="ui_board_1u"></span>

You can use the checkout button above to order this PCB directly from me. If I'm out of stock, please contact me by mail and I will organize a new manufacturing run (with a lead time of around 3 weeks).

The PCBs will be shipped ✉️ within a day or two from Switzerland.
Please make sure to select the correct shipping charge during checkout.
Within Switzerland is free 😎.

Here's what's included

  * Fully assembled and tested ui_board_1u
  * Machined Aluminum knob for the rotary encoder
  * Matching cap for the tactile button
  * Light-guides with diameter 5 mm and length 7.0 mm
  * Light-guides with diameter 5 mm and length 7.5 mm
  * A 27 cm long IDC ribbon cable
  * A male to male pin header, to connect to a PMOD host

![Photo of ui_board_1u with accessories](pics/ui_board_photo.jpg)

<script src="inventory.js"></script>
