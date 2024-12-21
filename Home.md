# Rimer SPC Single Board Computer

The Rimer SPC is a feature-rich single-board computer built around the powerful Microchip ATSAMD51J20A microcontroller. This documentation overviews the board's specifications, peripherals, and capabilities.

Key Features:

* Microcontroller: Atmel ATSAMD51J20A (ARM Cortex-M4F)
* Display: 3.2-inch IPS LCD (240x320 resolution) with capacitive touchscreen 
* Input: 40-key keyboard
* Storage: SD card slot,64KB I2C EEPROM
* Audio: Onboard speaker
* Connectivity: 
* USB 2.0 via USB-C connector
* 1x Serial port (UART, I2C) with 3.3V @ 125mA power output
* 2x 6-lane GPIO ports configurable as:
> * > Digital I/O
> * > SPI
> * > UART
> * > USART
> * > I2C
> * > TC 
> * > TCC





Power:

External power supply via USB-C

Battery options:

20mm x 60mm LIPO battery with onboard charger

16850 battery socket with onboard charger


***

## Rapid Prototyping and Development:

The Rimer SPC excels in enabling quick and efficient prototyping:

[ucosR](https://github.com/RimerSBC/Wiki/wiki/ucosR): Powerful BSP with Shell: The board ships with a comprehensive Board Support Package (BSP) featuring a FREE-RTOS-based shell, providing a command-line interface for easy interaction and control.

Built-in BASIC-D Interpreter:  A BASIC-D interpreter is integrated into the firmware, allowing for rapid development and testing of code directly on the device. 

Versatile Serial Communication: The multiple UART, USART, SPI, and I2C interfaces make connecting and interacting seamlessly with a wide range of sensors, actuators, and other peripherals.


                                +-------------------------+
                                |       Rimer SPC        |
                                +-------------------------+
                                |                         |
                                |   +-----------------+   |
                                |   |  ATSAMD51J20A   |   |
                                |   +-----------------+   |
                                |                         |
   +------+   +-----+   +-----+   +-----+   +--------+     |
   | USB-C|---|Power|---|Charger|---|Battery|---     |     |
   +------+   +-----+   +-----+   +-----+   +--------+     |
                                |                         |
   +------+                   +-----+                   +-----+
   |Serial|-------------------| GPIO|-------------------| GPIO|
   | Port |                   |(x12)|                   |(x12)|
   +------+                   +-----+                   +-----+
                                |                         |
   +-----+   +-----+           +-----+                   |
   |Keyboard|---|  ...  |---------|  ...  |---------------+
   +-----+   +-----+           +-----+                   |
                                |                         |
            +-----------------+   +-----+                |
            |  Touchscreen     |---| LCD |----------------+
            +-----------------+   +-----+
                                |                         |
                        +-------+   +-----+                |
                        | Speaker|---|  ...  |---------------+
                        +-------+   +-----+
                                |                         |
                        +-------+                         |
                        | SD Card|------------------------+
                        +-------+
