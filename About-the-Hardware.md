<a name="PrototypeHardware"/>


| Prototype Hardware| Name | Use  |
| ------ | ------ | ------ |
| <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/wemosd1.jpg"  width="160"> | [**Wemos D1 Mini**<br>ESP-8266 MCU](uploads/58bcce4ebeb75721a106e564013c5772/0A-ESP8266__Datasheet__EN_v4.3.pdf)  | The Microcontroller for the array of sensors. Can wirelessly access the internet which is used to gather the time and send out the full data pack of sensor readings. It has One Analog read which is being split up with a multiplexer to read both the Battery voltage level and the NOx sensor value as well.  |
| <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/BME680.jpg"  width="160"> | [**UBlox M8U**<br>GPS Breakout](https://www.sparkfun.com/products/16329) | A GPS module it is being used to gather latitude, Longitude, altitude as well as satellites in view (SIV). These readings are gathered from an I2C bus.   |
| <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/BME680.jpg"  width="160"> | [**BME680**<br>Environmental<br>Sensor Breakout](https://www.sparkfun.com/products/16466) | BME680 is a Environmental sensor that is used to gather Temperature, Pressure, Volatile organic compounds (VOC) and humidity and is read in to the microcontroller through the I2C bus |
| <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/max30105.jpg"  width="160"> | [**MAX30105**<br>Optical Particle<br>Sensor](https://www.sparkfun.com/products/retired/14045) | Max30105 is a particulate sensor that using red, green, and IR values which can be calibrated to find the concentration of particulates in the air and is read in through an I2C bus to the device |
| <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/mics.jpg"  width="160"> | [**MICS-2714**<br>NOx Sensor](https://sgx.cdistore.com/products/detail/mics2714-sgx-sensortech/333416/) | Nitrogen oxide sensor that reads a resistance of the sensor which can be calibrated to find the concentration of NOx particles in the air. It is read in through the Multiplexer and Analog in|
| <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/solarpanel.jpg"  width="160"> | [**Solar Panel**<br>270mA 5.5V<br>137x81mm](https://www.seeedstudio.com/1-5W-Solar-Panel-81X137.html) | Charges the Lipo batteries through sunlight and is regulated by the MCP73833 to ensure that the battery does not become over charged  |
| <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/antenna.jpg"  width="160"> | [**GNSS Antenna**<br>1558-1610Mhz](https://www.sparkfun.com/products/15246) | An antenna which is need for the NEO-M8U to receive a GPS signal  |
| <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/batt.jpg"  width="160"> | [**LiPo Battery**<br>1200mah 3.7V](https://www.adafruit.com/product/258) | The power supply of the device. Must be charged at a rate of 500mA or less. |
| <img src="https://cdn-blog.adafruit.com/uploads/2011/07/usblipo_LRG.jpg"  width="160"> | [**MCP73833**<br> USB LiIon/LiPoly charger - v1.2](https://www.adafruit.com/product/259)| Regulates the battery as to not allow the solar panel to over charge also function as a way to charge the battery through a USB mini-B  |
| <img src="https://www.ti.com/graphics/folders/partimages/INA331.jpg"  width="160"> | [**74LVC2G53**<br>2-channel analog multiplexer/demultiplexer](uploads/0b3d941560a115793baeb22ea43d0cd2/multiplexerDataSheet.pdf)| Is used to swap The analog pin from reading the battery voltage to the NOx sensors and back  |

## Prototype Hardware:
| | |  | |
| ------ | ------ | ------ | ------ |
| <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/wemosd1.jpg"  width="160"> | [**Wemos D1 Mini**<br>ESP-8266 MCU](https://docs.wemos.cc/en/latest/d1/d1_mini.html#documentation)<br>$9.00  |<img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/NEO-M8U.jpg"  width="160">| [**UBlox M8U**<br>GPS Breakout](https://cdn.sparkfun.com/assets/6/d/7/c/6/NEO-M8U_DataSheet__UBX-15015679_.pdf)<br>$69.95 |
| <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/BME680.jpg"  width="160"> | [**BME680**<br>Environmental<br>Sensor Breakout](https://cdn.sparkfun.com/assets/8/a/1/c/f/BME680-Datasheet.pdf)<br>$18.95 | <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/max30105.jpg"  width="160"> | [**MAX30105**<br>LED Optical Particle<br>Sensor](https://cdn.sparkfun.com/assets/learn_tutorials/5/7/7/MAX30105_3.pdf)<br>$13.95 |
| <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/mics.jpg"  width="160"> | [**MICS-2714**<br>NOx Sensor](https://sgx.cdistore.com/datasheets/sgx/1107-Datasheet-MiCS-2714.pdf)<br>$8.75 | <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/solarpanel.jpg"  width="160"> | [**Solar Panel**<br>270mA 5.5V<br>137x81mm](https://www.seeedstudio.com/1-5W-Solar-Panel-81X137.html)<br>$5.95 ||
| <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/antenna.jpg" width="160"> | [**GNSS Antenna**<br>1558-1610Mhz]()<br>$20.00 |<img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/batt.jpg" width="160"> | [**LiPo Battery**<br>1200mAH 3.7V](https://cdn-shop.adafruit.com/product-files/258/C101-_Li-Polymer_503562_1200mAh_3.7V_with_PCM_APPROVED_8.18.pdf)<br>$9.95 |

Cost of 1 full prototype without tax/shipping/volume discounts: $156.53 + cost of PCB board/wire/solder/acrylic

_note: Sparkfun has stopped producing the MAX30105 breakout used in our prototypes. It has been replaced by the MAX30101 breakout ($19.95)_

***
<a name="MQTTpayload"/>

## MQTT Payload
Data is concatenated into a string that adheres to the JSON format. It is then transmitted to AWS IoT Core using the MQTT protocol. Typical size is roughly 302 bytes per payload, which includes the 2 byte MQTT control header. The contents and structure of the payload can be altered with simple modification to the JSON.ino firmware file.
> **Example Payload:**
```json
{
    "clientID": "marcus",
    "timeID": 1606554411,
    "vcc": 4.98,
    "nox": 2.46,
    "latitude": 416545630,
    "longitude": -915309680,
    "altitude": 200000,
    "SIV": 8,
    "temp": 24.63,
    "humidity": 33.77,
    "pressure": 998.47,
    "voc": 47588,
    "red": 726,
    "green": 485,
    "IR": 507
}`