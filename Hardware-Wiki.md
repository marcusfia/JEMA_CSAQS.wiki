## Prototype Hardware:
| | |  | |
| ------ | ------ | ------ | ------ |
| <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/wemosd1.jpg"  width="160"> | [**Wemos D1 Mini**<br>ESP-8266 MCU](https://docs.wemos.cc/en/latest/d1/d1_mini.html#documentation)  |<img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/NEO-M8U.jpg"  width="160">| [**UBlox M8U**<br>GPS Breakout](https://cdn.sparkfun.com/assets/6/d/7/c/6/NEO-M8U_DataSheet__UBX-15015679_.pdf) |
| <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/BME680.jpg"  width="160"> | **BME680**<br>Environmental<br>Sensor Breakout | <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/max30105.jpg"  width="160"> | **MAX30105**<br>LED Optical Particle<br>Sensor |
| <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/mics.jpg"  width="160"> | **MICS-2714**<br>NOx Sensor | <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/solarpanel.jpg"  width="160"> | **Solar Panel**<br>270mA 5.5V<br>137x81mm ||
| <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/antenna.jpg"  width="160"> | **GNSS Antenna**<br>1558-1610Mhz |<img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/batt.jpg"  width="160"> | **LiPo Battery**<br>1200mAH 3.7V |

***

## Payload
Data is concatenated into a string that adheres to the JSON format. It is then transmitted to AWS IoT Core using the MQTT protocol. Typical size is roughly 302 bytes per payload, which includes the 2 byte MQTT control header.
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