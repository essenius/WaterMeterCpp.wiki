# Welcome to the WaterMeterCpp wiki!

## How it began

At home I have an Elster/Honeywell V200 water meter. This is an analog meter. I thought it might be a nice hobby project to see if I could create a digital interface for it, and feed that into my home automation system to be able to more closely monitor water consumption. 

When the water is running, you can see a red dial spin. That dial has what seems like a magnet in it, I figured that I might be able to use the changes in the magnetic field that it generates to detect that the dial is spinning and with that detect that water is running. So I took a [HMC5883L compass sensor](https://cdn-shop.adafruit.com/datasheets/HMC5883L_3-Axis_Digital_Compass_IC.pdf), connected it to an ESP32 board (I've used a SparkFun Thing and a NodeMCU, but any other should do), attached the sensor on top of the meter with some sellotape, and started experimenting.

I found out that indeed you can see changes in the magnetic field with running water. The signal was noisy, but the circular pattern was clear - at least with a high enough sample rate. I got quite good results at 100 Hz, which is a rate the sensor can still comfortably handle. I decided to take the XY plane, which gave the clearest signal.

The HMC5883L sensor has several ranges, from 1.3 Gauss to 8.1 Gauss. I empirically determined that the 4.7 Gauss range gives a decent result: the value is precise enough, and it is not saturating (i.e. delivering a value of -4096).

## The flow detection algorithm

The noise in the signal was also to be expected, since the water meter is in the meter cupboard which also contains a heat exchanger, a water pump and some other equipment, and of course the sensor itself also has some noise sensitivity. For noise reduction I used a [low pass filter](https://en.wikipedia.org/wiki/Low-pass_filter) on the measured value, which gives a smoothening effect. Low pass filters are cheap to calculate, don't require you to keep previous values, and have the same effect as averaging. 

So I first apply a low pass filter on the measured X and Y values. For the alpha value I used 0.2 which, with a 100Hz sampling interval, corresponds to a cut-off frequency of 4 Hz. The lower the alpha, the higher the smoothening effect and the more lag, and this looked like a reasonable compromise considering the expected frequency of pulses (about 3 per second during high flow rates).

Then I apply a [high pass filter](https://en.wikipedia.org/wiki/High-pass_filter) which gives a derivative effect, and it centers the signal around the origin. A high pass filter moves to 0 if nothing changes so if there is no running water, the signal will be at the origin. If water starts running, the signal moves away from the origin and starts rotating. For the high pass alpha I used 0.941, which corresponds to a cut-off frequency of 1 Hz so we can also still detect lower flow rates.

Next, I determine the distance from the origin. As high pass filters are nervous, I smoothen this distance via a low pass filter. That signal requires a bit more smoothing so I halved the alpha to 0.1. If the smooth distance passes a certain threshold, we are likely to have flow. 

The next point is determining what this 'certain' threshold is. I empirically determined that with length levels above 0.24 there is definitely flow, and below 0.1 there is a very high probability there is no flow. In between you can't really be sure. I use a scoring mechanism assigning 1 on or above 0.24, 0 below 0.1, and a linear scale in between, approximating the probability that there is flow based on just the distance from the origin.

To be able to detect flow quicker I also use the angle difference, which should be relatively even. For the angle we take the [ATAN2 function](https://en.wikipedia.org/wiki/Atan2), which delivers a value between -PI and PI. Especially when the signal is close to the origin this angle can be very noisy, and I determine that by taking the difference between angles of consecutive measurements, rounding that, and then applying a low pass filter. Values close to 0 mean no noise (i.e. flow). Then I use a similar scoring mechanism based on empirical data: when the angle difference is less than 0.01 there is flow, when it is larger than 0.09 there is no flow. 

Finally, I add the two scores and if that passes a threshold of 1.25, we can be reasonably certain we have flow. It means that either one of the two mechanisms is very sure, or both mechanisms are reasonably sure. This has proven to be a quite reliable way of detecting flow, and quicker than based on on one of these values on its own.

The next step is to find pulses in the signal. Every completed circle is a pulse. As the measurement point we take point where the angle changes from a positive value into a negative value. To reduce the impact of noise, we divide the space in 4 quadrants called Top (>PI/2), Positive (>=0), Negative (<0) and Bottom (<-PI/2). We have a pulse when we move from the Positive quadrant to the Negative quadrant. However we have to deal with some complications. 

1. The signal can be noisy, so it could happen that after a positive-negative move, we immediately get a negative-positive move, followed again by a positive-negative move. That would give us 2 pulses. We resolve that by introducing an indicator whether we are searching for a pulse or not. We switch on that indicator when we move from the Negative quadrant into the Bottom quadrant, and switch it off after the first pulse candidate.

2. The ATAN2 function has a discontinuity: it moves from -PI to +PI. That would give a difference of about 2 PI, which in angles is the same as 0. The angle can also jitter a bit, so we might get a difference of around -2 PI as well if that happens around the discontinuity. So we correct that difference by subtracting 2 PI if it is greater than PI, and adding 2 PI if it is less than -PI. That way, we will never see large differences in flow.

3. With fast flows, it can happen that a quadrant is skipped (e.g. go directly from Top to Negative without getting a value in the Positive range). So we need to make the detection methods robust enough to deal with that.

## Detecting outliers

Sometimes we get outliers in the sensor measurements, such as a sudden difference of an order of magnitude. This can have external causes, like someone touching the sensor. So we need to try and detect/eliminate those as well. Since we don't know in advance in what range the measured values are in absolute terms, we maintain the average distance from the origin of the raw sample value, and if the distance of the new sample is too far off from that, we discard it. Now we need to find a good value for this threshold. In the test measurements with different sensor ranges, the largest observed distance difference was 120 milliGauss. We take double that as the threshold for outliers. Then we calculate it back to raw measurement values using the sensor range gain.

## Show me the code!
If you want to see how this math was all translated to code, see [FlowMeter.cpp](https://github.com/essenius/WaterMeterCpp/blob/master/WaterMeterCpp/FlowMeter.cpp).

## About the rest of the code
If you have looked at the [code](https://github.com/essenius/WaterMeterCpp), you might have seen it has become quite substantial. That's because of a number of requirements I had:
1. Make the device an MQTT client using the [Homie convention](https://homieiot.github.io/), which my home automation system understands natively. 
1. This in turn implies we need a carrier for the MQTT messages. I chose Wifi - natively supported in ESP32, simple to connect to my existing MQTT broker. I don't have the need to optimize power consumption as the device runs off the mains (or actually connected to a Raspberry PI which is connected to the mains).
1. All HTTP communication uses at least TLS 1.2 - no unencrypted data in the ether.
1. Minimize the impact of communication services (WiFi, Serial) on the timing of measurements. This means making good use of the two processors that the ESP32 has, which in turn comes with the need for reliable inter-process communication (queues).
1. Allow upgrading the firmware of the device without having to unplug it using [OTA](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/system/ota.html).
1. Avoid the hardcoding of secrets and configuration data, so I could use multiple devices (call it "test" and "production") using the same binaries.
1. Provide logging over the serial port, so troubleshooting becomes easier.
1. Show important states/events (e.g. connected to WiFi, water running, error condition, upgrading firmware) on the device itself. I started out with LEDs, but later switched to an 128x32 OLED display.
1. Monitor its own stack and heap consumption and trigger a warning if a value becomes critical.
1. The sensor is not entirely stable and sometimes stops responding. The device needs to be able to detect that and resolve it without having to reboot the entire device.
1. I'm a fan of Test Driven Development, and I was using this project to figure out whether it was possible to do TDD with ESP programming, while still using the Arduino IDE for the interaction with the actual device. 

In essence, what it has become is a quite generic sensor management system that should be not that hard to morph into managing another type of sensor.