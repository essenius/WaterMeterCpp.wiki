# Welcome to the WaterMeterCpp wiki!

## How it began

At home I have an Elster/Honeywell V200 water meter. This is an analog meter. I thought it might be a nice hobby project to see if I could create a digital interface for it, and feed that into my home automation system to be able to more closely monitor water consumption. 

When the water is running, you can see a red dial spin. That dial has what seems like a magnet in it, I figured that I might be able to use the changes in the magnetic field that it generates to detect that the dial is spinning and with that detect that water is running. So I took a [QMC5883L compass sensor](https://github.com/e-Gizmo/QMC5883L-GY-271-Compass-module/blob/master/QMC5883L%20Datasheet%201.0%20.pdf), connected it to an ESP32 board (I'm using a SparkFun Thing, but any other should do), attached the sensor on top of the meter with some sellotape, and started experimenting.

I found out that indeed you can see changes in the magnetic field with running water. The signal was noisy, but the pattern was clear - at least with a high enough sample rate. I got quite good results at 100 Hz, which is a rate the sensor can still comfortably handle.

## The detection algorithm

As said the signal was quite noisy. That was also to be expected, since the water meter is in the meter cupboard which also contains a heat exchanger, a water pump and some other equipment. For noise reduction I used a low pass filter on the measured value, which gives a smoothening effect. Low pass filters are cheap to calculate, don't require you to keep previous values, and have the same effect as averaging.

The next step is to find peaks in this smoothened signal. In mathematics, to find peaks in a function you take the derivative and find zeroes there. When the derivative moves from a positive value to a negative value we have found a peak. An approximation for a derivative is a high pass filter, but that can become quite noisy again. So we apply another low pass filter to that derivative to smoothen it, and we use a threshold of a bit less than 0 as an extra safety net against noise. With that, we have high confidence that when we see a drop below that value we have just passed a peak in the signal. Then in theory all we need to do is count those peaks, and determine the number of peaks per liter of water. 

## Detecting outliers

However reality is of course a bit more complex. Sometimes we get outliers in the sensor measurements, such as a sudden difference of an order of magnitude. So we need to detect those as well. Since we don't know in advance in what range the measured values are in absolute terms, we calculate the amplitude of the signal, which we approximate by taking the absolute value of difference between the signal and the smoothened signal. If that passes a certain threshold, we have an anomaly, which we deal with by ignoring it. 

Another thing that could hurt us is the start-up effect. Smoothening filters need to settle in. So we don't use the first few measurements either.

## Show me the code!
If you want to see how this math was all translated to code, see [FlowMeter.cpp](https://github.com/essenius/WaterMeterCpp/blob/master/WaterMeterCpp/FlowMeter.cpp).

## About the rest of the code
If you have looked at the code, you might have seen it has become quite substantial. That's because of a number of requirements I had:
1. Make the device an MQTT client using the [Homie convention](https://homieiot.github.io/), which my home automation system understands natively. 
1. This in turn implies we need a carrier for the MQTT messages. I chose Wifi - natively supported in ESP32, simple to connect to my existing MQTT broker. I don't have the need to optimize power consumption as the device runs off the mains.
1. All HTTP communication uses at least TLS 1.2 - no unencrypted data in the ether.
1. Minimize the impact of communication services (WiFi, Serial) on the timing of measurements.
1. Allow upgrading the firmware of the device without having to unplug it using [OTA](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/system/ota.html).
1. Avoid the hardcoding of secrets and configuration data, so I could use multiple devices (call it "test" and "production") using the same binaries.
1. Provide logging over the Serial, so troubleshooting becomes easier.
1. Show important states/events (e.g. connected to WiFi, water running, error condition, upgrading firmware) via LEDs. There should also be a regularly flashing signal to make obvious that the device has not frozen.
1. Monitor its own stack and heap consumption and trigger a warning if a value becomes critical.
1. The QMC5883L is not entirely stable and sometimes stops responding. The device needs to be able to detect that and resolve it without having to reboot the entire device.
1. I'm a fan of Test Driven Development, and I was using this project to figure out whether it was possible to do TDD with ESP programming, while still using the Arduino IDE for the interaction with the actual device. 

In essence, what it has become is a quite generic sensor management system that should be not that hard to morph into managing another type of sensor.