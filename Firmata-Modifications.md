Over the years we've collected several modifications of Firmata that add functionality to Snap4Arduino. These allow you to make use of devices that are not supported by the protocol by default, such as ultrasound distance sensors, LCD screens or capacitive sensors.

These are user-contributed and, as such, we do not maintain or support them directly. We recommend getting in contact with their authors if things do not work as expected.

If you have built a Firmata modification that is not listed here, please let me know and I'll add it to the list.

# Using a Modified Firmata

All of these modifications come in at least two files. The first one usually contains the word `Firmata` and has `.ino` file extension. This is the Firmata modification that you need to push to the board by means of the Arduino IDE.

The other file(s) have a `.xml` extension, and contain blocks that you can import into Snap4Arduino to make use of the new functionalities offered by the modification. You can just drag and drop the file into Snap4Arduino to import it.

Take in account some of these will require specific wiring into your board, so please check out the articles or blog posts. In the event that there is no documentation, you will need to resort to taking a look at the `.ino` Firmata file to find out where the device is meant to be connected. Some of these modifications allow you to connect your device to arbitrary pins. You'll find this out by taking a look at the blocks after importing them into Snap4Arduino. Basically, it depends on whether the blocks let you choose a pin or not.

# List of Modified Firmatas

For each device, there are several modifications that support it. We list them all below.

## Ultrasound Distance Sensors

- [Edutec's Ultrasound Firmata](http://blog.s4a.cat/2015/03/31/Ultrasound-Library-for-Snap4Arduino.html).
- [Matthew Canham's Ultrasonic HC SR04 Firmata](https://github.com/mdcanham/Snap4Arduino-Firmata/tree/master/Ultrasound_HC_SR04Firmata)
- [Joan Guillén's SA5Firmata](https://github.com/jguille2/SA5/)
- [Chris Clay's Robotics Unleashed](https://github.com/chrisclaynz/Robotics-unleashed)

## LCDs

- [Edutec's LCD Firmata](http://blog.s4a.cat/2015/03/24/LCD-Library-for-Snap4Arduino.html)
- [Matthew Canham's LCDFirmata](https://github.com/mdcanham/Snap4Arduino-Firmata/tree/master/LCDFirmata)
- [Chris Clay's Robotics Unleashed](https://github.com/chrisclaynz/Robotics-unleashed)

## Capacitive Sensors

- [Edutec's Snap4ArduinoDev](https://github.com/edutec/Snap4ArduinoDev)

## DHT11 Humidity & Temperature Sensors

Although temperature and humidity can be read in regular Snap4Arduino by using simpler analog sensors, DHT11 will provide better, more accurate readings.

- [Edutec's Snap4ArduinoDev](https://github.com/edutec/Snap4ArduinoDev)
- [Joan Guillén's SA5Firmata](https://github.com/jguille2/SA5/)
- [Chris Clay's Robotics Unleashed](https://github.com/chrisclaynz/Robotics-unleashed)

## Buzzers (tone)

In regular Snap4Arduino you can make a buzzer beep, but you won't be able to control its tone. The following Firmata modifications will let you do so:

- [Joan Guillén's SA5Firmata](https://github.com/jguille2/SA5/)
- [Matthew Canham's BuzzerFirmata](https://github.com/mdcanham/Snap4Arduino-Firmata/tree/master/BuzzerFirmata)

## Stepper Motors

Support for steppers by default is in the way. In the meantime, you can use these Firmata modifications:

- [Edutec's Snap4ArduinoDev](https://github.com/edutec/Snap4ArduinoDev)

## Keypads

- [Matthew Canham's KeypadFirmata](https://github.com/mdcanham/Snap4Arduino-Firmata)

## PulseIn and PulseOut Readings

- [Joan Guillén's SA5Firmata](https://github.com/jguille2/SA5/)

## Nunchuk Sensors

- [Joan Guillén's SA5Firmata](https://github.com/jguille2/SA5/)

## Sending and Receiving Messages Over Infrared

By using an IR receiver and, for example, a TV remote.

- [Joan Guillén's SA5Firmata](https://github.com/jguille2/SA5/)

## Using an Adafruit NeoPixel Strip

- [Jay Hayes' NeoPixelFirmata](https://raw.githubusercontent.com/iamvery/artoo-neopixel/master/firmata/StandardFirmata-NeoPixel.ino) and our own [NeoPixel blocks library](https://raw.githubusercontent.com/bromagosa/Snap4Arduino/master/src/libraries/NeoPixel.xml)

## Controlling a Braccio robot arm

- [Our own](https://raw.githubusercontent.com/bromagosa/Snap4Arduino/master/src/libraries/arduino/BraccioFirmata/BraccioFirmata.ino) BraccioFirmata and [Braccio library](https://raw.githubusercontent.com/bromagosa/Snap4Arduino/master/src/libraries/braccio.xml).