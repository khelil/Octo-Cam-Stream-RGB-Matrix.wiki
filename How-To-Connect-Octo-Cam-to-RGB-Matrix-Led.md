![](https://i.imgur.com/RD7xcf4.png)

# Step 1 / Inventory

Here what you need :
- [Octo Cam](https://shop.pimoroni.com/products/octocam-pi-zero-w-project-kit)
- [RGB LED Matrix Panel](https://shop.pimoroni.com/products/rgb-led-matrix-panel?variant=35962488650)
- [Adafruit RGB Matrix HAT](https://www.adafruit.com/product/2345)
- Rasperry Pi (of course)
 
# Step 2 / Cam

Follow this [tutorial](https://learn.pimoroni.com/tutorial/sandyj/motioneye-os-on-your-octocam) to install MotionEyeOs on the Octo Cam. You’ll have to configure your cam as [Fast Network Camera](https://github.com/ccrisan/motioneyeos/wiki/Fast-Network-Camera) to be able to reach it as stream. This is done simply on the configuration panel with your browser.
 
# Step 3 / RGB Matrix Led

You’ll have to solder your adafruit component and plug it on your Raspberry Pi. Follow this [long tutorial](https://learn.adafruit.com/adafruit-rgb-matrix-plus-real-time-clock-hat-for-raspberry-pi), it bring you to install this amazing library: [Rpi-rgb-led-matrix](https://github.com/hzeller/rpi-rgb-led-matrix).
Once it's done, you’ll have to compile the Video Viewer exec to be able to read video file and streams, follow instructions [here](https://github.com/hzeller/rpi-rgb-led-matrix/tree/master/utils).
 
# Step 4 / Stream me baby

One you’ve finished all steps, you’ll just have to execute the right command to read the stream, and the magic happen. I've ended executing this command ligne : 

`sudo ./video-viewer http://192.168.0.18:8081 --led-gpio-mapping=adafruit-hat -f --led-cols=32 --led-slowdown-gpio=2`

`192.168.0.18:8081` is the Octo Cam adress with the right port for streaming<br>
`--led-gpio-mapping=adafruit-hat` specify adafruit model<br>
`--led-cols=32` size of the led panel<br>
`--led-slowdown-gpio=2` if you get some glitchs add this props<br>

