<a name="PrototypeHardware"/>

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