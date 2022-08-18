# Topic format
```
<NameSpace>/<GroupID>/<MessageType>/DeviceID
```
Example:
```
CRCiber/ProjectOne/DDATA/esp32-0c3259b12
```
## NameSpace and GroupID
Names to describe an organization or project and subgroups or project.

Examples:
```
CRCiber/ProjectOne
MyHouse/Bedroom
University/BioLab
```
## MessageType
The there are four message types: DBIRTH, DDEATH, DDATA, DCMD
### DBIRTH
DBIRTH (Device Birth) is the message sent as soon as the device is connected. 
The DBIRTH payload could include a simple status message as well as a description of the device and data being sent as well as the commands available.

The DBIRTH payload is JSON data and can be configured upon initialization, the default is:
```
{"status": "online"}
```
Example:
```
Topic: CRCiber/BioLab/DBIRTH/esp32-0c3259b12
Payload: {"status": "online"}
```
### DDEATH
DDEATH (Device Death) is the message sent after the MQTT broker loses contact with the device. The message is stored in the MQTT Broker's Last Will and Testament (LWT) for the device.

The DDEATH payload is JSON data and can be configured upon initialization, the default is:
```
{"status": "offline"}
```
Example:
```
Topic: CRCiber/BioLab/DDEATH/esp32-0c3259b12
Payload: {"status": "offline"}
```
### DDATA
DDATA (Device Data) messages are JSON data.

Example:
```
Topic: CRCiber/BioLab/DDATA/esp32-0c3259b12
Payload: {"temperature": 25.34, "humidity": 65.3, "co2": 540}
```
### DCMD
DCMD (Device Command) messages are sent to devices. The device subscribes to the DCMD topic upon initialization. If a JSON payload contains keys contained in the <settings> object, they are updated and stored simultaneously in the settings JSON file.
## DeviceID
The DeviceID is automatically generated upon initialization using the internal unique ID of the ESP32.