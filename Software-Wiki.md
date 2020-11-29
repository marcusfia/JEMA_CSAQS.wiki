<a name="top"/>

<a name="Guide"/>

## User Guide - Interactive Map
to be implemented



<a name="Design"/>

## Design Overview
The Interactive Map and Time Series Plots pages were developed with two primary design aspects in mind. User experience and performance. The following aspects were considered for user experience design:
- *Minimalism*: The user interface takes up only a small portion of the display, allowing for the large interactive map to occupy a vast majority of space on the user's screen.
- *Ease of Use*: All elements to control every aspect of that page is in view - or easily accessible - at all times. By using the fully responsive Bootstrap framework, we were able to create a single page to display sensor data. The user interface scales to allow simple interaction on any device, including mobile devices where the interface was designed to be used by many users with only one hand.
- *Performance*: All visual components of the page have been created using CSS with the exception of the modal navigation glyphs and data markers which are SVG. This allows scalability and smooth performance on most devices.

| Screenshots |
| :----------:|




## Technicals

The payload that is expected to be ingested into the interactive map is formatted per the [2016 RFC7946](https://tools.ietf.org/html/rfc7946) specification of [geoJSON](https://geojson.org/). This was chosen because LeafletJS has native support for ingesting geoJSON formatted data and parsing it for use on their maps. We also felt that due to the wide range of GIS software suites and tools that support geoJSON, it would provide a high level of future compatibility.


> Our geoJSON payload:
```javascript
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Point",
        "coordinates": [
          -917120936,
          414834969
        ]
      },
      "properties": {
        "clientID": "trappist",
        "temp": "25.5",
        "humidity": "24.97",
        "pressure": "986.46",
        "altitude": "176525",
        "voc": "32293",
        "red": "3129",
        "green": "294",
        "IR": "3239",
        "vcc": "3.31",
        "nox": "2.15",
        "time": ""
      }
    }
  ]
}
```
Latitude and Longitude data is fed directly into LeafletJS which takes care of parsing the data. Parsed data is then processed by our JavaScript file which assembles a data marker for each sensor.

```javascript
feature.properties.clientID
feature.properties.temp
feature.properties.humidity
feature.properties.pressure
feature.properties.altitude
feature.properties.voc
feature.properties.red
feature.properties.green
feature.properties.IR
feature.properties.vcc
feature.properties.nox
feature.properties.time
```
Above we see that by using basic JavaScript syntax for accessing objects, the data is now fully available and ready to be consumed by the front-end.







<a name="Credits"/>

## Credits
| Resources Used  |        |                                                                                   
| :--------------:| :----- |
| <img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/leaflet_logo.png" height="70">|[**LeaftletJS 1.6**](http://www.leafletjs.com)|
|<img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/bootstrap-logo.svg" height="70">|[**Bootstrap 4.5**](http://www.getbootstrap.com) |
|<img src="https://github.com/marcusfia/JEMA_CSAQS/blob/main/wiki/images/300px-Esri_logo.svg.png" height="70">|[**ESRI World Imagery**<br>Tileset](https://www.arcgis.com/home/webmap/viewer.html?useExisting=1) | 

