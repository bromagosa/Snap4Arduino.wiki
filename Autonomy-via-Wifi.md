This guide shows how to use Snap4Arduino wirelessly by using an [ESP8266 module](https://en.wikipedia.org/wiki/ESP8266). We will need to program the module so that it acts as a bridge between Wifi and the Arduino serial port, so that Snap4Arduino can send and receive data without the need of a cable.

The code that allows Snap4Arduino to work via wireless (including as the Wifi-serial bridge sketch) was contributed by [Ove Risberg](https://launchpad.net/~ove-risberg).

## Programming the Module

There are two ways to do so. If you own a USB-UART module you can program the ESP8266 right away, but if you do not, you can always use an Arduino board to program it.

### With a USB-UART Module

### Using an Arduino as a Programmer

These modules work at 3.3v, which is why we'll need to build a simple voltage divider or we risk damaging it. Some ESP8266 modules happen to be able to take 5v at TX, so if that's your case you can omit the voltage shifter. 

If you can't get it to work, please recheck the wiring. It's very important that both the Arduino reset pin and the ESP8266 GPIO0 pins are connected to GND.

#### Wiring the Module

