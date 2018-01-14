# Si4713 lib
## Si4713 by Silicon Labs

Si4713 is a FM Radio Transmitter of Si4710/11 Family which Provides:
* RDS
* Receive Power Scan

Please visit: [SiLabs Si4710/11 page](https://www.silabs.com/products/audio-and-radio/fm-radios/si4710-11-radio-transmitters) for further info.

## Adafruit si4713 breakout

This library was developed using [Adafruit Si4713 breakout](https://www.adafruit.com/product/1958).

This breakout provides a 11 pins (+1 Antenna pin) shield which could be easily connected to Arduino based system:
* Vin 3.3/5V capable
* I2C communication via SDA/SCL pins
* 2 I2C Addresses (configurable via CS pin)
* 2 GPIO
* Analog Audio input via 3.5" Audio Jack connector or 2 (Rin & Lin ) pins.

## Wiring

* Connect Vin to a 3.3/5V pin of your Arduino-based board (I used a NodeMCU Amica v2 for development which provides 3.3V ouput voltage and an Arduino UNO for test which provides 5V output voltage).
* Connect GND to common power/data ground
* Connect the SCL pin to the I2C clock SCL pin on your Arduino. (I used "D2" pin on NodeMCU, on Arduino UNO commonly it is A5 pin)
* Connect the SDA pin to the I2C data SDA pin on your Arduino. (I used "D1" pin on NodeMCU, on Arduino UNO commonly it is A4 pin)
* Connect the RST pin to a free digital pin (I Used "D3" pin on NodeMCU and digital 12 on Arduino UNO).
* Connect Audio Jack to a Music player (I used my phone headphone output)

Optional:
* CS pin by default is not wired. In this configuration Si4713 i2c address is 0x63. If you need to change it you could short to GND this pin, making Si4713 configured to 0x11 I2C address.

## How to install it 

Please refer to: [Arduino Library install ](https://www.arduino.cc/en/Guide/Libraries)

## How to use it:

include in your sketch:
> #include <Si4713.h>

Create a Si4713 object:
> Si4713 Radio;

Then in your setup():
> Radio.begin( SCL_PIN, SDA_PIN, I2C_ADDR, RST_PIN);

passing the wiring configuratoion described in above section. 
Please note: if you use a NodeMCU configured as I used (D2, D1, 0x63, D3), you could simply use:
> Radio.begin();