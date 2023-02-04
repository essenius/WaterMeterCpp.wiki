# Connector State Machine

Wifi connections can be flaky, especially if you have a sensor in a space with a lot of electrical and metal devices. So we need the sensor manager to be able to recover from lost connections - and that can be losing the entire Wifi connection or just losing the MQTT connection.

I like separations of concerns, so I don't get logic that handles the sensor readings mixed with logic that handles the connection. Since ESP32s have nice multitasking features, I decided to create a task to take care of keeping the connection up and running. A good way of doing that is using a state machine.
```mermaid
  stateDiagram-v2 TD;
    [*]-->Init;
    Init-->WifiConnecting;
    WifiConnecting-->Init;
    WifiConnecting-->WifiConnected;
    WifiConnecting-->Disconnected;
    WifiConnected-->Init;
    WifiConnected-->RequestTime;
    WifiConnected-->Disconnected;
    Disconnected-->WifiConnecting;
    RequestTime-->SettingTime;
    RequestTime-->CheckFirmware;
    SettingTime-->CheckFirmware;
    SettingTime-->Disconnected;
    CheckFirmware-->WifiReady;
    CheckFirmware-->[*];
    WifiReady-->MqttConnecting;
    WifiReady-->Disconnected;
    MqttConnecting-->MqttConnected;
    MqttConnecting-->WatingForMqttReconnect;
    WatingForMqttReconnect-->WifiReady;
    MqttConnected-->MqttReady;
    MqttConnected-->WifiReady;
    MqttReady-->Disconnected;
    MqttReady-->WifiReady;

    E-->G;
    A-->H;
    G-->H;
```

![Connector State Machine](https://www.plantuml.com/plantuml/png/VL9D2y8m3BttL_Giv2yKOI9uy3853-AXRD4LNSUwYFZlRPmVpJQzbEIzl3OlpRmZ6-XQNtJMU8y5DK5lo1BgjIqgvr7jPmSD9HYzyeuK7nf2J7Vkw5uQvqzAfboH85WgaG6OXUkA7sJKvjXUiQEjgr4bCLCR97vXH879AYpEInVgcmseaheH9p8mqU80whlFqPPtzOaYkcw94jCoPPNbODa4Pd9yEHpN9G3RdrI99eI0nz2NlgbtVsAgAV6zAIq1yKi3Hn-wrybv_la-CCzD6Ip4BtHqqQILEVeoBka3 "Connector State Machine")

The process starts with an `Init`, which ensures we're in a disconnected state, and starts Wifi. Then it changes state to `WifiConnecting`, which waits for a certain time to get connected, after which it hands over to the `WifiConnected` state. If the wait times out, it moves to `Disconnected`, unless this happened more than a few times, after which it moves to `Init` to give the process a bit harder kick. If we arrived in `WifiConnected`, the next step is setting the time. Also here it's possible that we lose connection (`Disconnected`). If the time check times out, we move back to `WifiConnected` to try again. If setting the time succeeds, we move to checking for a firmware update (`CheckFirmware`). Note: we need the time for that because the communication uses HTTPS, so we need to be able to check certificate validity. We do this check only once, because we only want this to happen right after booting. If there is a new firmware, the machine will reboot. If not, we move to `WifiReady`, which in turn hands over to `MqttConnecting` which initiates the connection with the MQTT broker. If it can't connect right away, it will retry every two seconds via `WaitingForMqttReconnect`. Once connection is established we move to `MqttConnected`, which takes care of announcing the device according to the Homie spec if it hasn't done so in the last hour. Then it moves to `MqttReady`, which is the work state that sends or receives MQTT messages. This happens via a queueing mechanism we'll discuss separately. 

In the `MqttReady` state we can lose connection with the MQTT broker, which brings us back to `WifiReady`, which in turn will try to reconnect to the broker. We can also lose the entire WiFi connection, and then we move to `Disconnected` to re-establish Wifi.
