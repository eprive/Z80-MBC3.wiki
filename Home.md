# Welcome to the Z80-MBC3 wiki!

This project is the 2021 branch of a project that was originally designed by Fabio Defabis ( nickname "Just4Fun" ). With his Z80 single board computer, he won a prize at the Hackaday design challenge in 2017. And following that success an update called the Z80-MBC2 was published on Github, Facebook and Instructables.

The former design (Z80-MBC2) is able to run several operating systems, including CP/M 2.2, CP/M 3, Q/PM, UCSD Pascal and Collapse OS.
The Z80-MBC3 makes use of a different microcontroller for the IOS but maintains compatibility the MBC2, and will thus run all the Z80 applications without modification. The main objective of the revision 3 is to further simplify the hardware and reduce component count. The ATmega32A is replaced by a more recent ATmega4809 which has additional features that make some of the components of the MBC2 superfluous. The generation of the WAIT signal is handled by a Configurable Custom Logic (CCL) block, and the RAM bank decoding logic is implemented in the event system of the ATmega4809.

The firmware for the ATmega4809 was developed with Microchip's Studio IDE. That was necessary because the Arduino IDE does not have support for the ATmega4809.

Some other features were added :
- The ATmega4809's internal clock oscillator can run up to 20MHz, and generate a 10MHz clock for the Z80 CPU.
  So it will run 25% faster than the Z80 on the MBC2.
- An analogue input was added. It can be used for an external 0 - 5 Volt signal, or an onboard potentiometer.
- IOS functions were added to enable communication with any external I2C peripheral.
- An on board beeper. Sounding `<BELL>` characters, or by command.

and deleted :

- Serial handshaking pins absent.
- The LEDs signalling the IOS activity were left out.
- The MCP23017 was replaced with a PCF8574, having only 8 GPIO pins.
  It is however possible to attach an external MCP23017 board to the main board replacing the PCF8574,
  or add additional PCF8574 ICs for up to a total of 64 remote GPIOs.


