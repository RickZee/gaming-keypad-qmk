First you need to set up a QMK environment, here are the relevant links and the QMK documentation:

QMK Website: https://qmk.fm/
QMK Firmware: https://github.com/qmk/qmk_firmware/tree/master
You'll probable want the toolbox too 
QMK Toolbox: https://github.com/qmk/qmk_toolbox
There's a CLI thingy you can use too but I don't think you need it so leave it alone unless you find out that you do need it
QMK CLI: https://github.com/qmk/qmk_cli
To make the MCU enter Bootloader mode you need to press and let go the RESET button while holding down the BOOT button, this will make the dev board appear on whatever computer you're using. I don't know how to flash the right firmware so you'll have to figure that out too.

The layout editor I used: (I'll send the raw JSON under this message) https://www.keyboard-layout-editor.com/#/
-------------------------------------------------------------------------------------- 
QMK Firmware
Open-source keyboard firmware for Atmel AVR and Arm USB families
GitHub
GitHub - qmk/qmk_firmware: Open-source keyboard firmware for Atmel ...
Open-source keyboard firmware for Atmel AVR and Arm USB families - qmk/qmk_firmware
Open-source keyboard firmware for Atmel AVR and Arm USB families - qmk/qmk_firmware
GitHub
GitHub - qmk/qmk_toolbox: A Toolbox companion for QMK Firmware
A Toolbox companion for QMK Firmware. Contribute to qmk/qmk_toolbox development by creating an account on GitHub.
A Toolbox companion for QMK Firmware. Contribute to qmk/qmk_toolbox development by creating an account on GitHub.
GitHub
GitHub - qmk/qmk_cli: A program to help users work with QMK
A program to help users work with QMK. Contribute to qmk/qmk_cli development by creating an account on GitHub.
A program to help users work with QMK. Contribute to qmk/qmk_cli development by creating an account on GitHub.

Pin Layout:

```text
         ┌──────┐
     ┌───┘______└───┐
Row2 ┤ D0      VBUS ├ X
Col2 ┤ D1       GND ├ GND
Col3 ┤ D2     +3.3V ├ +3.3V
Col4 ┤ D3       D10 ├ X
Col5 ┤ D4        D9 ├ Row1
Col1 ┤ D5        D8 ├ Row3
Row4 ┤ D6  B  R  D7 ├ Row5
     └─────╨──╨─────┘
```
