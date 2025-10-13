# API sources

## Address -> Geo Coordinates

https://nominatim.openstreetmap.org/search?q=Hj%C3%A4rtstensv%C3%A4gen%205,%20Kungs%C3%A4ngen&format=json

```yaml
[{"place_id":395759605,"licence":"Data © OpenStreetMap contributors, ODbL 1.0. http://osm.org/copyright","osm_type":"node","osm_id":12467232012,"lat":"59.4941636","lon":"17.7377017","class":"place","type":"house","place_rank":30,"importance":5.522468909738335e-05,"addresstype":"place","name":"","display_name":"5, Hjärtstensvägen, Lärksoppen, Brunna, Kungsängen, Upplands-Bro kommun, Stockholms län, 196 36, Sverige","boundingbox":["59.4941136","59.4942136","17.7376517","17.7377517"]}]
```

https://nominatim.openstreetmap.org/search?q=Kungsgatan%2084,%20Stockholm&format=json

https://nominatim.openstreetmap.org/search?q=Kungsgatan%2084,%20Stockholm,%20Sweden&format=json

## Geo Coordinates - Time Zone

https://api.sunrisesunset.io/json?lat=38.907192&lng=-77.036873

"timezone":"America/New_York","utc_offset":-240}


## Geo Coordinates - Weather, Pollen, Air pollution

```yaml
https://api.open-meteo.com/v1/forecast?latitude=59.4786&longitude=17.7483&current=temperature_2m,is_day,weather_code,wind_direction_10m,wind_speed_10m,precipitation,rain,snowfall,showers,apparent_temperature,relative_humidity_2m,cloud_cover,pressure_msl,surface_pressure,wind_gusts_10m&timezone=Europe%2FBerlin&forecast_days=1&wind_speed_unit=ms
```

```yaml
https://api.open-meteo.com/v1/forecast?
latitude=59.4786&longitude=17.7483
&current=temperature_2m,is_day,weather_code,wind_direction_10m,wind_speed_10m,precipitation,rain,snowfall,showers,apparent_temperature,relative_humidity_2m,cloud_cover,pressure_msl,surface_pressure,wind_gusts_10m
&timezone=Europe%2FBerlin
&forecast_days=1
&wind_speed_unit=ms
```

## Country -> Holiday

https://openholidaysapi.org/swagger/index.html

ISO 3166-1  - https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes  Sweden = SE

ISO 639-1   - https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes  Sweden = SV

https://openholidaysapi.org/PublicHolidays?countryIsoCode=SE&validFrom=2025-01-01&validTo=2025-12-31

https://openholidaysapi.org/PublicHolidays?countryIsoCode=SE&validFrom=2025-01-01&validTo=2025-12-31&languageIsoCode=SV
