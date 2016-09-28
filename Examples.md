## [Thingspeak](https://thingspeak.com/channels/new)
Add a custom URL in the form

ht<span>tp://</span>api.thingspeak.com/update?key=**[KEY]**&field1=**%CO2%**&field2=**%TEMP%**

* [KEY] - the ThingSpeak write API key
* %CO2%, %TEMP%, %...% - See [Placeholders](Placeholders)

## [OpenHAB](http://www.openhab.org/)
Integration with OpenHAB can be done via the [OpenHAB MQTT Binding](https://github.com/openhab/openhab/wiki/MQTT-Binding). For MQTT details for vESPrino see [MQTT-Configuration](MQTT-Configuration).
Some example MQTT Message definitions:

    topic/temp:%TEMP%
    topic/co2:%CO2%

## [DomoticZ](http://domoticz.com/)
Integration with DomoticZ can be achieved either via MQTT or via HTTP. 
### MQTT
For MQTT details for vESPrino see [MQTT-Configuration](MQTT-Configuration).
Some example MQTT Message definitions:

    domoticz/in:{"idx":3,"nvalue":0,"svalue":"%HUM%"}
    domoticz/in:{"idx":4,"nvalue":0,"svalue":"%CO2%"}

