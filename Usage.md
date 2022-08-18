## JSON settings file
`settings.json` stored in / of the esp32.

The key/values `Interval` and `led` are examples of optional variables that can be used by the program and changed on the fly using the `DCMD` topic. The rest of the key/values are mandatory.

Note: If the broker does not use username/password used closed empty quotes "" as the values.
```
{
"Broker": "my-broker-url.com",
"User": "broker_username", 
"Pass": "broker_password", 
"Topic": "Organization/Lab/",
"Port": 1883,
"SSL": false,
"Interval": 10000,
"led": "off"
}
```
## Main.py file 
Example usage:
`main.py`
```
from chispa import Chispa
from time import ticks_ms
import network

print("Connecting to WLAN...")
wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect("ssid", "password")
while not wlan.isconnected():
    pass
print(wlan.ifconfig())

settings_file = 'settings.json'

chispa = Chispa(settings_file)

def checkwifi():
    while not wlan.isconnected():
        sleep_ms(500)
        print(".")
        wlan.connect()

start_time = ticks_ms()

# Returns True if interval has passed
def ready_to_publish():
    global start_time
    if ticks_ms() - start_time > chispa.settings['Interval']:
        start_time = ticks_ms()
        return True
    else:
        return False

while True:
    checkwifi()
    chispa.update() # required in main loop
    
    if ready_to_publish():
        payload = {'Temp': 25, 'Humidity': 77}
        chispa.send(payload)
```