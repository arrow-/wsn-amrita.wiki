The build could be automated using the Arduino IDE, but my custom header files conflict with the general Arduino headers. Specifically, ISR (Interrupt Service Routines) are predefined for all hardware and cannot be modified for the project use case.
Now, we are independant of the arduino platform *(which is some good and lots of bad)*. Hence the manual build!
A `Makefile` is available.

Here's a breakdown of any Atmel Flashing FYI:

* First compile `MAIN.c`. Linking happens later.
`avr-gcc -c -g -Os -Wall -fno-exceptions -ffunction-sections -fdata-sections -mmcu=atmega8 -DF_CPU=16000000L -MMD -DUSB_VID=null -DUSB_PID=null -DARDUINO=105 -D__PROG_TYPES_COMPAT__ MAIN.c -o MAIN.o`

* Now compile all modules: utimer, userial, uadc, etc.<br>
`avr-gcc -c -g -Os -Wall -fno-exceptions -ffunction-sections -fdata-sections -mmcu=atmega8 -DF_CPU=16000000L -MMD -DUSB_VID=null -DUSB_PID=null -DARDUINO=105 -D__PROG_TYPES_COMPAT__ utimer.c -o utimer.o`

* Add them all to our custom library called `libavrutils.a`.<br>
`avr-ar rcs libavrutils.a utimer.o`

* Generate a `.elf` and link against `libavrutils.a`.<br>
`avr-gcc -Os -Wl,--gc-sections -mmcu=atmega8 -o MAIN.elf MAIN.o libavrutils.a -L.`<br>
`avr-objcopy -O ihex -j .eeprom --set-section-flags=.eeprom=alloc,load --no-change-warnings --change-section-lma .eeprom=0 MAIN.elf MAINeep`<br>
`avr-objcopy -O ihex -R .eeprom MAIN.elf MAIN.hex`

* Flash the hex *(for ATmega8 boards)*. *For this command you must install Arduino IDE.*<br>
`avrdude -C/usr/share/arduino/hardware/tools/avrdude.conf -v -patmega8 -carduino -P/dev/ttyUSB0 -b19200 -D -Uflash:w:MAIN.hex:i`