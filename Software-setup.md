# 1. Downloads and installations

Note: If​ you have previously added other libraries and see error message "XXX library is already installed", ​​​​I would recommend you delete them first (instruction:​​ https://stackoverflow.com/questions/16752806/how-do-i-remove-a-library-from-the-arduino-environment). Due to different configurations of your Arduino IDE installation, if you see any error messages regarding missing libraries during later compiling, just google it and install to your IDE. 

## 1. Install through library manager
Go to the library manager of Arduino IDE (instruction: https://www.arduino.cc/en/Guide/Libraries), search and install **Adafruit PWM Servo Driver**, **IRremote** and **QList**. 

## 2. Install by adding .ZIP library
Go to https://github.com/jrowberg/i2cdevlib, download the zip file and unzip. Find MPU6050/ and I2Cdev/ ​in​ the Arduino folder. ​Add their .ZIP library one by one.​

## 3. Add 20MHz board (only for Petoi's NyBoard board coming with the kit) 
Add board "Arduino Pro or Pro Mini (5V, 20 MHz) w/ ATmega328P" in Arduino IDE. 

1. Locate the files

Mac location: /Users/**UserName**/Library/Arduino15/packages/arduino/hardware/avr/**version#**/

Windows location: C:\Program Files(x86)\Arduino\hardware\arduino\avr\

You should find a **boards.txt** already there. 

2. Make a copy of **boards.txt** in case you want to roll back. 

You can download my [boards.txt](https://github.com/PetoiCamp/OpenCat/blob/master/Resource/20MHzBoard/boards.txt) file, or:

Edit your **boards.txt** with admin privilege. Find the section of ```pro.name=Arduino Pro or Pro Mini``` and insert the ```## Arduino Pro or Pro Mini (5V, 20 MHz) w/ ATmega328P``` code block. Save and quit your editor. 
```
##############################################################

pro.name=Arduino Pro or Pro Mini

pro.upload.tool=avrdude
pro.upload.protocol=arduino

pro.bootloader.tool=avrdude
pro.bootloader.unlock_bits=0x3F
pro.bootloader.lock_bits=0x0F

pro.build.board=AVR_PRO
pro.build.core=arduino
pro.build.variant=eightanaloginputs

## Arduino Pro or Pro Mini (5V, 20 MHz) w/ ATmega328P
## --------------------------------------------------
pro.menu.cpu.20MHzatmega328=ATmega328P (5V, 20 MHz)

pro.menu.cpu.20MHzatmega328.upload.maximum_size=30720
pro.menu.cpu.20MHzatmega328.upload.maximum_data_size=2048
pro.menu.cpu.20MHzatmega328.upload.speed=57600

pro.menu.cpu.20MHzatmega328.bootloader.low_fuses=0xFF
pro.menu.cpu.20MHzatmega328.bootloader.high_fuses=0xDA
pro.menu.cpu.20MHzatmega328.bootloader.extended_fuses=0xFD
pro.menu.cpu.20MHzatmega328.bootloader.file=atmega/ATmega328_20MHz.hex

pro.menu.cpu.20MHzatmega328.build.mcu=atmega328p
pro.menu.cpu.20MHzatmega328.build.f_cpu=20000000L

## Arduino Pro or Pro Mini (5V, 16 MHz) w/ ATmega328P
## --------------------------------------------------
pro.menu.cpu.16MHzatmega328=ATmega328P (5V, 16 MHz)

pro.menu.cpu.16MHzatmega328.upload.maximum_size=30720
pro.menu.cpu.16MHzatmega328.upload.maximum_data_size=2048
pro.menu.cpu.16MHzatmega328.upload.speed=57600

pro.menu.cpu.16MHzatmega328.bootloader.low_fuses=0xFF
pro.menu.cpu.16MHzatmega328.bootloader.high_fuses=0xDA
pro.menu.cpu.16MHzatmega328.bootloader.extended_fuses=0xFD
pro.menu.cpu.16MHzatmega328.bootloader.file=atmega/ATmegaBOOT_168_atmega328.hex

pro.menu.cpu.16MHzatmega328.build.mcu=atmega328p
pro.menu.cpu.16MHzatmega328.build.f_cpu=16000000L
```
3. Download [ATmega328_20MHz.hex](https://github.com/PetoiCamp/OpenCat/blob/master/Resource/20MHzBoard/bootloaders/atmega/ATmega328_20MHz.hex) and put it in your Arduino folder ./bootloaders/atmega/. You should see other bootloaders with .hex suffix in the save folder.

4. Restart your Arduino IDE. In **Tools->Boards**, select **Arduino Pro or Pro Mini**. You should find **ATmega328P (5V, 20 MHz)** in **Processor** menu. If you cannot find it, your Arduino IDE may be using another path. Search **boards.txt** in all the folders on your computer. 

## 4. Download OpenCat
Download a fresh ​OpenCat repository from GitHub. Open any **testX.ino** sketch with **test** prefix. Choose board as **Arduino Pro or Pro Mini** and​ compile. There should be no error messages. Upload the sketch to your board and you should see messages in the serial monitor. Make sure that your baudrate setting (57600) and board frequency(16MHz or 20MHz) matches with the configuration. If there're input prompts, make sure you set "No line ending". Otherwise the invisible '\n' or '\r' characters will confuse the parsing function. 

![serialMonitor](https://github.com/PetoiCamp/OpenCat/blob/master/Resource/Images/serialMonitor.png)

## 5. Config Raspberry Pi serial port (optional)
In Pi's terminal, type ```sudo raspi-config```.

Under **Interface** option, find **Serial**. Disabled the serial login shell and enable the serial interface.

[A good tutorial on Instructable](https://www.instructables.com/id/Read-and-write-from-serial-port-with-Raspberry-Pi/)

If you plug Pi into NyBoard's 2x5 socket, the serial should be automatically connected. Otherwise pay attention to the Rx and Tx pins on your own Ai chip, and its voltage rating. The Rx on your chip should connect to the Tx of NyBoard, and Tx should connect to Rx.

# 2. Arduino IDE as interface
With the FTDI to USB chip connecting NyBoard and Arduino IDE, you have the ultimate interface to communicate with NyBoard and even change every byte on it. 

I have define a set of serial communication token for NyBoard: