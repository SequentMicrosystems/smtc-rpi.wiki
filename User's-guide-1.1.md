## General Description

![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/881fe881-d9d8-4f98-8b32-17d24ae3ebd4)

Compatible with all Raspberry Pi versions from Zero to 5, this card offers a compact and inexpensive
solution for reading and storing data from up to 64 thermocouple temperature sensors. Using 24 bit
delta-sigma A/D converters with four channels each, the card achieves better than 0.1% accuracy. Field
calibration with a precision 100Ω resistor can lead to 0.01% precision.

The card is compatible with all Raspberry Pi versions from Zero to 4. It shares the I2C bus using only two
of the Raspberry Pi’s GPIO pins to manage all eight cards. This feature leaves the remaining 24 GPIOs
available for the user.

The on-board RS485/MODBUS port permits almost unlimited expandability. The port can be driven in
slave mode from Raspberry Pi, or can be used to control the card using the MODBUS protocol from a
standard PLC, without the need of a Raspberry Pi.

The on-board hardware watchdog can be programmed to monitor the Raspberry Pi and cut the power
to reset it in case of software lockup.

A tactile push button can be programmed to shut down the Raspberry Pi without using a keyboard and
monitor.


## Features

- Eight Thermocouples DAQ 8-Layer Stackable HAT for Raspberry Pi
- Supports Thermocouples type J, K, T, N, E, B, R and S
- 24 bit delta-sigma A/D converters
- Ultra-low drift (0.005μV/ºC) low offset (50μV) amplifiers
- Factory accuracy: 1%
- Maximum accuracy (through calibration): 0.1%
- Maximum acquisition speed 40 cps
- RS485/MODBUS transceiver with in and out ports
- Programmable threshold LEDs on all inputs
- Pluggable Connectors 26-16 AWG wires for power and RS
- On-board hardware watchdog
- Reverse polarity power supply protection
- General Purpose Pushbutton
- On-board resettable fuse
- Command line
- Python library
- Node-RED example
- Modbus RTU
- OpenPLC module


## What's in Your Kit

1. Eight Thermocouples DAQ 8-Layer Stackable HAT for Raspberry Pi

![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/e09acc0e-23a2-4d49-bece-6e46eb293257)

2. Mounting hardware
    - Four M2.5x18mm male-female brass standoffs
    - Four M2.5x5mm brass screws
    - Four M2.5 brass nuts

![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/55ef06f2-bdac-43e0-9282-a80c2dbd56a4)

3. Two jumpers

![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/55de5b06-fc53-42f4-bbed-a461df9dfdc8)

> You do not need the jumpers when using only one Card. See Stack Level Jumpers section if you
plan to use multiple cards.

4. All the required female mating connectors

![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/9dea27b6-38c2-42c3-a235-b85c1a7264d7)


## Quick Start-up Guide

1. Plug your card on top of your Raspberry Pi and power up the system

2. Enable I2C communication on Raspberry Pi using raspi-config.

3. Install the software from github.com:
```bash
cd
git clone https://github.com/SequentMicrosystems/smtc-rpi.git
cd smtc-rpi
sudo make install
```

4. Run the software:
```bash
smtc
```

The program will respond with a list of available commands.


## Board Layout

![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/f0578ba4-64a9-4e45-8e4c-7eed90cf42fa)

1. RS485 input port
2. Ten thermistors increase measurement accuracy
3. Screw-mount connectors for thermocouples
4. Blinking power led
5. Eight threshold programmable input leds
6. RS485 output port
7. PCB gaps for temperature isolation
8. Stack level selection switches
9. RS485 terminator and selector


## Configuration Dip Switch

The right three position of the connector J11 are used to select the stack level of the card:

![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/38d48e9d-174b-48e7-980c-fe60b735ea54)

The three rightmost switches select the stack level. The next two switches 485-RX and 485-TX are used
to connect the RS485 transceiver directly to the Raspberry Pi. The leftmost switch enables the
terminator resistor of the RS485 port. Set this on if the card is the last one in the RS485 chain.


## Stack Level

The left right positions of the switch SW1 are used to select the stack level of the card:

| | ![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/523edc8e-65d5-4e7b-b118-8e09578d6656) | ![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/78d7205a-18d2-4986-8cdf-8da7c89381ff) | ![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/4893662c-c9af-4465-8559-5bddf567ac53) | ![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/709cc56c-20d9-4025-82fa-2295a6439dd2) | ![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/ce9c18c2-8997-44ea-8195-63262b59a0fd) | ![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/b1bdb24a-4282-44df-b55f-ec74da415875) | ![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/e31d8a24-1d58-4068-8674-4b151459e111) | ![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/66016761-8af1-4816-85ef-368648ca86de) |
|:---------------:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **Stack Level** | 0  | 1  | 2  | 3  | 4  | 5  | 6  | 7  |
| **I2C Address** |0x50|0x51|0x52|0x53|0x54|0x55|0x56|0x57|

## RS-485/modbus Communication

The Eight Thermocouples Card contains a standard RS485 transceiver which can be accessed both by the
local processor and by Raspberry Pi. The desired configuration is set from three bypass switches on the
configuration DIP switch.

If switches are on, Raspberry Pi can communicate with any device with an RS485 interface. In this
configuration the Eight Thermocouples Card is a passive bridge which implements only the hardware
levels required by the RS485 protocol. To use this configuration, you need to tell the local processor to
release control of the RS485 bus:

```bash
smtc 0 wcfgmb 0 0 0 0
```

If switches are off, the card operates as MODBUS slave and implements the MODBUS RTU protocol. Any
MODBUS master can access all the card's inputs, and set all the outputs using standard MODBUS
commands. A detailed list of commands implemented can be found on GitHub:

https://github.com/SequentMicrosystems/smtc-rpi/blob/main/MODBUS.md

In both configurations the local processor needs to be programmed to release (jumpers installed) or
control (jumpers removed) the RS485 signals. See the command line online help for further information.


## Raspberry Pi Header

![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/67e014ff-7628-4842-ad65-e95ade0d8f70)


## Power Requirements

The Eight Universal Inputs Card requires an external 5VDC/3A regulated power supply. Power is supplied
to the board through the dedicated connector in the upper right corner (see BOARD LAYOUT). Reverse
polarity protection ensures the card is not damaged if power is applied the wrong way. The card
supplies the 5V required by the Raspberry Pi through the watchdog circuit which can cut the power to
reset the Raspberry Pi in case of software lockup.

A local 3.3V regulator powers the digital circuits.

**POWER CONSUMPTION:** 50 mA @ +5V

**ON BOARD RESETTABLE FUSE:** 3A/8V


## Thermocouple Inputs

Thermocouples can measure a wide range of temperatures, based on the metals used. The following
table is a brief summary of thermocouple types and temperatures:

![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/9f462036-844f-4979-91e5-5945b1f33452)

The board can read thermocouple type J, K, T, N, E, B, R and S, thus covering a very large temperature
range. The compensation for the thermocouple type is done in software. Thermocouples of multiple
types can be mixed and matched on the same board, providing complete flexibility for the user.


## Hardware Watchdog

The Eight Thermocouples Card contains a built-in hardware watchdog which will guarantee that your
mission-critical project will continue running even if Raspberry Pi software hangs up. After power up the
watchdog is disabled, and becomes active after it receives the first reset.

The default timeout is 120 seconds. Once activated, if it does not receive a reset from Raspberry Pi
within 2 minutes, the watchdog cuts the power and restores it after 10 seconds.

Raspberry Pi needs to issue a reset command on the I2C port before the timer on the watchdog expires.
The timer period after power up and the active timer period can be set from the command line. The
number of resets is stored in flash and can be accessed or cleared from the command line. All the
watchdog commands are described by the online help function.


## Mechanical Specifications

![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/6111be72-8d9b-42d0-a116-d02129e17573)

The Eight Universal Inputs card conforms to the Sequent Microsystems Industrial Format HATs for
Raspberry Pi. All cards in this class have the same dimensions, the same connectors, 9 LEDs and a
pushbutton located in the same position. A 3D model for a modular, stackable enclosure is available for
download from our website.


## Software Setup

1. Have your Raspberry Pi ready with the latest OS.

2. Enable I2C communication:
```bash
sudo raspi-config
```

![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/92829301-b3c7-4775-854f-2038cbc987e0)

![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/7581e362-ef97-4d92-ac60-35479a777e1e)

![image](https://github.com/SequentMicrosystems/smtc-rpi/assets/63238534/c2e346ce-149a-47ec-a041-e42ab92114cf)

3. Install the `smtc` software from github.com:
```bash
cd
git clone https://github.com/SequentMicrosystems/smtc-rpi.git
cd smtc-rpi
sudo make install
```

4. Run the software:
```bash
smtc
```
> The program will respond with a list of available commands.

- Run `smtc -h` for online help.

- After installing the software, you can update it to the latest version with the commands:
```bash
cd ~/smtc-rpi
git pull
sudo make install
```