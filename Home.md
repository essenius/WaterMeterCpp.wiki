# Welcome to the WaterMeterCpp wiki!

## How it began
At home I have an Elster/Honeywell V200 water meter. This is an analog meter. I thought it might be a nice hobby project to see if I could create a digital interface for it, and feed that into my home automation system to be able to more closely monitor water consumption. 

When the water is running, you can see a red dial spin. That dial has what seems like a magnet in it, I figured that I might be able to use the changes in the magnetic field that it generates to detect that the dial is spinning and with that detect that water is running. So I took a [HMC5883L compass sensor](https://cdn-shop.adafruit.com/datasheets/HMC5883L_3-Axis_Digital_Compass_IC.pdf), connected it to an ESP32 board (I've used a NodeMCU-32s, but any one should do), attached the sensor on top of the meter with some Sellotape, and started experimenting.

I found out that indeed you can see changes in the magnetic field with running water. The signal was noisy, but you could determine clear differences between when water was running and when it was not. I saw the clearest (somewhat circular) pattern in the XY plane, so I decided to use that.

The HMC5883L sensor has several ranges, from 1.3 Gauss to 8.1 Gauss. I empirically determined that the 4.7 Gauss range gives a decent result: the value is precise enough, and it is not saturating.

## Reducing the noise
The noise in the signal was to be expected, since the water meter is in the meter cupboard which also contains a heat exchanger, a water pump and some other equipment, and of course the sensor itself also has some noise sensitivity. 

The largest source of noise appeared to be electrical devices, particularly the water pump. To reduce the noise of that significantly, I used a sampling rate of 100 Hz and a moving average over 4 samples. Since the mains frequency is 50 Hz, that filter cancels out a lot of the AC noise, and a very clear (although still somewhat noisy) elliptical pattern appeared when water was running.

## Detecting flow
The next challenge is how to follow that pattern without getting caught in the remaining noise. First I tried a combination of [low pass](https://en.wikipedia.org/wiki/Low-pass_filter) and [high pass](https://en.wikipedia.org/wiki/High-pass_filter) filters and then looking for extreme values in the X and Y plane. That gave quite decent results, but was not always able to deal with anomalies, like someone touching the water meter or even making a picture.

Another issue was that water isn't always running at the same speed - if you take a shower, then the flow is much faster than if a tap is dripping. The shower usage was obvious, bit the dripping tap usage often got lost in the noise.

Then I came across an [article that described how to fit ellipses to data points](https://autotrace.sourceforge.net/WSCG98.pdf). I figured that if it was possible to determine the parameters of the ellipse, I could detect pulses much easier, but also have a much more accurate way to eliminate anomalies. And the issue of slow water usage could be resolved by applying a threshold on the difference between a used sample and the next sample to be used: if that difference is larger than the noise threshold, you can be quite sure the point is relevant, and furthermore this more or less normalizes the number of samples per cycle: the upper bound is the circumference of the ellipse divided by the noise distance. This is useful because a good fit requires a set of points that cover more than about 60% of the circumference.

I found [an existing C++ implementation](https://github.com/mericdurukan/ellipse-fitting) that uses the [Eigen3 library](https://eigen.tuxfamily.org/index.php?title=Main_Page) to do the necessary mathematics. There is an [Eigen 3 port for Arduino](https://github.com/hideakitai/ArduinoEigen) and with some tweaks I could make the code work. However, I ran into memory issues with that, so I decided to build my own [matrix library](https://github.com/essenius/Matrix) to use in the fitting. I also rewrote the ellipse fitting code into an [Ellipse Fit](https://github.com/essenius/EllipseFit) library, which does as little as possible in the fitting process and uses as little memory as possible to 1) make sure the code is fast enough and 2) not run out of memory on the small ESP32. Both of these can be built as Arduino libraries.

When you have the parameters of the ellipse, getting a pulse becomes quite easy: take a reference angle from the center of the ellipse to the sample, and count a pulse if the sample passes that angle. For the angle we take the [ATAN2 function](https://en.wikipedia.org/wiki/Atan2), which delivers a value between -PI and PI. I arbitrarily chose -PI/2 as the reference point, i.e. moving from the 4th quadrant into the 3rd quadrant (lowest Y value). To deal with remaining jitter, we only start searching for the reference point once we have passed the top (highest Y value). 

## Responding to change
Since the signal isn't entirely stable (there is a lower frequency sinusoid signal), the parameters of consecutive ellipses change somewhat - slightly different centers and radiuses. Therefore we need to keep regularly fitting the ellipse. Since this is quite compute intensive, we don't want to do that too often. It was empirically determined that the ellipses have a circumference of between 60 and 80. With an HMC5883L on the 4.7 Gauss range, the noise per dimension is 4 units, which makes the noise distance 5.66 (sqrt(2*4^2). Since we do a moving average over 4 samples, that noise gets reduced with a factor sqrt(4) = 2, i.e. 2.82. That means we need ~24 (~70/2.12) samples to cover a full ellipse. We take a bit of margin and go for 32, so we would still have a full fit with a circumference of 90. This means we will do a fit after every 32 relevant samples.

While this works quite well, there is still a remaining issue. While anomalous points are eliminated, with a series of consecutive anomalies a few might happen to be on the ellipse, and are not discarded. If that then results in traversing across the quadrants, it might cause a pulse count. For example, this happened once when taking a picture of the setup, which apparently also emits electromagnetic radiation. Taking a photo takes much longer than the sample time, so this might even cause a new fitting with the anomalous measurements. How to deal with that is still to be determined. 

## Starting up

One last challenge is the first cycle. We don't have a fitted ellipse then yet, so we don't know the center, but we still need to determine pulses during that time. What we can do instead is approximate the tangential angle of the ellipse by calculating the angle between the previous sample and the current sample. That follows a similar pattern as the angle from the center, with about PI/4 (90 degrees) difference. So the reference point for that becomes moving from the 3rd to the 2nd quadrant. 

## Detecting outliers

Sometimes we get outliers in the sensor measurements, such as a sudden difference of an order of magnitude. This can have external causes, like someone touching the sensor. If we know the parameters of the ellipse, we can also determine the distance of the sample from the latest fitted ellipse. If that distance is more than the noise distance, we have an anomaly that we should ignore. We determine the distance by projecting the point from the center of the ellipse onto the ellipse, and determining the difference between the original sample and its projection. That isn't entirely accurate, but since the radiuses aren't that much different it is still a reasonable approximation.

For the first cycle, detecting anomalies is much more difficult, so we accept the (remote) risk that the first cycle contains an anomaly.

## Accuracy

I've found out empirically that every liter of water generates 16.43 pulses. I let the sensor run a couple of days, and it was never off more than 1.5 liter with the analog meter, and several times spot on. That with a usage of 1500 liter in that period gives an accuracy of about 0.1%.

## Show me the code!

If you want to see the flow detection mechanism, see [FlowDetector.cpp](https://github.com/essenius/WaterMeterCpp/blob/master/WaterMeter/FlowDetector.cpp)

## Other requirements

If you have looked at the [code](https://github.com/essenius/WaterMeterCpp), you might have seen it has become quite substantial. That's because of a number of requirements I had:
1. Make the device an MQTT client using the [Homie convention](https://homieiot.github.io/), which my home automation system understands natively. 
1. This in turn implies we need a carrier for the MQTT messages. I chose Wi-Fi - natively supported in ESP32, simple to connect to my existing MQTT broker. I don't have the need to optimize power consumption as the device runs off the mains (or actually connected to a Raspberry PI which is connected to the mains).
1. All HTTP communication uses at least TLS 1.2 - no unencrypted data in the ether.
1. Minimize the impact of communication services (Wi-Fi, Serial) on the timing of measurements. This means making good use of the two processors that the ESP32 has, which in turn comes with the need for reliable inter-process communication (queues).
1. Allow upgrading the firmware of the device without having to unplug it using [OTA](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/system/ota.html).
1. Avoid the hardcoding of secrets and configuration data, so I could use multiple devices (call it "test" and "production") using the same binaries (and of course to prevent sharing secrets).
1. Provide logging over the serial port, so troubleshooting becomes easier.
1. Show important states/events (e.g. connected to Wi-Fi, water running, error condition, upgrading firmware) on the device itself. I started out with LEDs, but later switched to an 128x32 OLED display.
1. Monitor its own stack and heap consumption and trigger a warning if a value becomes critical.
1. The sensor is not entirely stable and sometimes stops responding. The device needs to be able to detect that and resolve it without having to reboot the entire device.
1. I'm a fan of Test Driven Development (TDD), and I was using this project to figure out whether it was possible to do TDD with ESP programming, while still using the Arduino IDE for the interaction with the actual device. 

## Build architecture

As said, I wanted to apply TDD and that's not very convenient when done directly on an ESP32. So I decided to do unit testing in Visual Studio using Google Test. To make that work, I made a [mock implementation of the ESP32 libraries that I needed](https://github.com/essenius/esp32-mock). I also created separate libraries for matrix manipulations and ellipse fitting. And to be able to use the libraries easily in the Visual Studio project, I made them available via [my own VCPKG registry](https://github.com/essenius/vcpkg). With this, I can fully unit test the application in Visual Studio, and then the only thing I need to do to deploy to the ESP32 is copy over the source files into the Arduino IDE project location, renaming `WaterMeter.cpp` to `WaterMeter.ino`, building the project in the Arduino IDE, exporting the binary to my OTA store, and rebooting the ESP32 to make it grab the new binary.

## Application architecture

_tbd_

In essence, what it has become is a quite generic sensor management system that should be not that hard to morph into managing another type of sensor.