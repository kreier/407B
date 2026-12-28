# RFID 125 kHz Reader with 1602 display

<img src="https://raw.githubusercontent.com/kreier/rfid/main/docs/IMG_7965.jpg" width="55%">

RFID reader for 125 kHz with 1602 display on Arduino. This is how our setup at the American International School Vietnam looks like:

<img src="https://raw.githubusercontent.com/kreier/rfid/main/docs/IMG_7966.jpg" width="45%"> <img src="https://raw.githubusercontent.com/kreier/rfid/main/docs/image/IMG_7968.jpg" width="45%">

### The display encourages you to ...

<img src="https://raw.githubusercontent.com/kreier/rfid/main/docs/display.jpg" width="45%">

And that's all the Arduino behind it. Next time we use plexiglas to be more transparent :)
<img src="https://raw.githubusercontent.com/kreier/rfid/main/docs/backside.jpg" width="45%">


Find the latest code in [`kreier/rfid`](https://github.com/kreier/rfid/blob/main/arduino/rfid-125.ino) or use the local sketches in this folder:

- [`RFID_AISVN5.ino`](RFID_AISVN5.ino) — basic reader with progress bar
- [`RFID_AISVN6.ino`](RFID_AISVN6.ino) — adds uptime display
- [`RFID_AISVN7.ino`](RFID_AISVN7.ino) — multiple tags and improved serial buffer drain
- [`nametag_aisvn.ino`](nametag_aisvn.ino) — nametag display variant
- [`uptime.ino`](uptime.ino) — standalone rollover-safe uptime helper

## Materials

All materials were ordered at [CỬA HÀNG IC ĐÂY RỒI](https://icdayroi.com/). Total cost: 231.000₫ (10 US$). This is the list:

1. [Arduino UNO R3 DIP](https://icdayroi.com/arduino-uno-r3-dip) 110.000₫ Arduino Uno
2. [Module RFID RDM6300 125KHz giao tiếp UART](https://icdayroi.com/module-rfid-rdm6300-125khz-giao-tiep-uart) 59.000₫ RFID interface 125 kHz
3. [LCD1602 xanh lá 5V](https://icdayroi.com/lcd1602-xanh-la-5v) 30.000₫ LCD display, 16 symbols in 2 rows
4. [Module I2C giao tiếp LCD1602, LCD1604, LCD2004](https://icdayroi.com/mach-chuyen-giao-tiep-lcd1602-lcd1604-lcd2004-sang-i2c) 14.000₫ I2C adapter for display
5. [Bó dây jumper 100MM](https://icdayroi.com/bo-day-jumper-100mm) Some jumper wires 18.000₫

## Building steps

* Connect the RFID kit to the Arduino, as well as the 1602 with the I2C adapter and 4 wires
* Upload one of the sketches listed above. Don't forget the library for the `hd44780` controller and the `hd44780_I2Cexp` expansion class.

Got to [the wiki](https://github.com/kreier/rfid-125/wiki) for further details. We work on a new RTL-SDR to visualize the communication between the cards on the 125 kHz and 13.56 MHz frequency.

## Old pictures from 2018

The display encourages you to ...
![](https://raw.githubusercontent.com/kreier/rfid/main/docs/display.jpg)

And that's all the Arduino behind it. Next time we use plexiglas to be more transparent :)
![](https://raw.githubusercontent.com/kreier/rfid/main/docs/backside.jpg)
