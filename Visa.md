# Visa 

An display showing time, date and weather project. The display used is MAX7219.

Many current projects has not addressed the situation where there is different versions of MAX7219 and they are quite static.

A user needs to change the code and compile their own version, which is strange since the common MAX7219 libraries supports dynamic changes.

The other goal is to reduce the need to register to get a API key and the goal is zero API keys.

## Interesting libraries / API sources

### Address to Geo coordonates
https://nominatim.openstreetmap.org/search?q=<street address, city, country>&format=json


### Weather data
- [Open Meteo](https://open-meteo.com/en/docs)

This source can also deliver pollen, air pollution so people with allergic symptoms and air pollution sensitivities.

https://github.com/Szybet/open-meteo-arduino

### File manager
- [File manager example](https://github.com/peff74/ESP8266_ESP32_Web_File_Manager)

## Searching for:

### API for converting street address to Geo coordinates
- Not an API but a web https://gps-coordinates.org/
- Another web https://www.latlong.net/

### API for Geo coordinates to correct Time Zone


### API for holidays







## Visa dependencies

### Display hardware

MAX7219


### Time

#### Time zone

#### Daylight saving correction to time

### Weather

[Open meteo API](https://open-meteo.com/en/docs)

[open-meteo-arduino](https://github.com/Szybet/open-meteo-arduino)

### Pollution

[Open meteo API](https://open-meteo.com/en/docs)