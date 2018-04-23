[CSIconnection]:https://drive.google.com/uc?export=download&id=1vyKPFu8BgeGpqH6Xhzu3Ekiuhyc4vJnT
[Desktopimage]:https://gumstix-yocto.s3.amazonaws.com/2018-04-21/raspberrypi-cm3/rocko/gumstix-xfce-image-raspberrypi-cm3.rpi-sdimg.xz
[rpicamerascript]:https://drive.google.com/uc?export=download&id=1THBzrG_2duMrMpdZIczZ9IC3HFMqaDwh
[gumstix-ov5640.dtsi]:https://drive.google.com/uc?export=download&id=1OST-i7YEL2dFJI9XOi923g5PxTiydT_X
[gumstix-dragonboard.dts]:https://drive.google.com/uc?export=download&id=1IRGN0gAe8RDCGcHbKh4gYdciXqLHcZ
[touchscreenribbonconnection]:https://drive.google.com/uc?export=download&id=1MxzTuzKVY6Ow0QLZNe9Zwv8ggt1N5Oa8
[DSIconnection]:https://drive.google.com/uc?export=download&id=1UqQDlGw09q8Ule2mU_YBv40ZpUbamQrk
[OSD 5.5" AMOLED DSI Touch Display]:https://store.gumstix.com/cameras-displays-gps/displays/osd-55-dsi-display.html
[Aerocore 2CD for Dragonboard 410C]:https://store.gumstix.com/aerocore-2cd-for-dragonboard.html
[KaiLapTech OV5640-V4320]:https://store.gumstix.com/cameras-displays-gps/cameras/klt-ov5640.html
[connectwifidesktop]:https://drive.google.com/uc?export=download&id=1wQaEA5u9SfyQmCFenQMvm9WTe1Mk_LPE
[Geppetto]:https://geppetto.gumstix.com
[OV5640 CSI-2 Test Board]:https://geppetto.gumstix.com/#!/design/2077
[5V/3.5A US Power Adapter]:https://store.gumstix.com/accessories/wall-adapters/5v35a-us-power-adapter.html
[Gumstix Pi Compute FastFlash]:https://store.gumstix.com/raspberry-pi-cm-fast-flash.html

# OV5640 Camera Instruction on Raspberry Pi Compute Module 3

## Gumstix Hardware Involved
#### [OV5640 CSI-2 Test Board] Created by [Geppetto]
#### [KaiLapTech OV5640-V4320]
#### [Gumstix Pi Compute FastFlash]
## Get Software Ready - Prepare a SD card
To prepare a SD card for the Raspberry Pi Compute Module 3, follow Instructions from raspberrypi.org to get ready to flash the EMMC on CM3.

At Gusmtix, we have a [Gumstix Pi Compute FastFlash] designed for you to flash the EMMC.

Also, we offer a **ddable desktop image**:

Download 
[HERE][Desktopimage] (contact support@gumstix.com for more recent image)

Extract the file and simply run when you have a clean SD card (minimum 4G) plugged in your host machine:
```
$ sudo dd if=<name of the image.rpi-sdimg> of=<location of the SD card> bs=4M && sync
```
Note: change ```<name of the image.rpi-sdimg>``` accordingly, ex: gumstix-xfce-image-raspberrypi-cm3.rpi-sdimg

Note: change ```<location of the SD card>``` according to your machine, ex: /dev/sdX

This might take a while, so let's start to connect the hardware together!
## How to connect?

### Connect Cameras

On this board, there are one CSI (camera) connector labeled as "RPI CM CAMERA", connect it with one of our [KaiLapTech OV5640-V4320] sale at Gumstix.

### Connect HDMI

Connect a HDMI monitor with the HDMI port on the board labeled as "RPI CM HDMI" (refer to above image)

### Connect Power
Power up the board with our [5V/3.5A US Power Adapter]

## Camera Test Script
After a successful boot up, login as "**root**".

To use the testing script, first, you need to have Internet access.
### Connect to the Internet
#### Ethernet
The only way to have Internet is through a USB to Gigabit Ethernet Adapter. 

### Download the Script
#### Method 1: 
Download the script to test the cameras on your console:
```
$ wget "https://drive.google.com/uc?export=download&id=1THBzrG_2duMrMpdZIczZ9IC3HFMqaDwh" -O cam_gstreamer_h264_stream_rpicm3.sh
$ chmod 777 cam_gstreamer_h264_stream_rpicm3.sh
```
#### Method 2:
Download the script [HERE][rpicamerascript]

### Run the script
Now, run the script as below and follow the instructions in the console:
```
$ ./cam_gstreamer_h264_stream_rpicm3.sh
```
This script is an example of gstreamer code that use OV5640 camera with H264 encoding and UDP stream over Internet.

## Other Camera Test "gstreamer" Commands
### Capture one image

Run following to capture an image:
```
gst-launch-1.0 -v v4l2src num-buffers=1 ! 'video/x-raw,width=640,height=480,format=UYVY,framerate=10/1' ! jpegenc ! filesink location=image01.jpeg

gst-launch-1.0 -v v4l2src num-buffers=1 ! 'video/x-raw,width=1920,height=1080,format=UYVY,framerate=10/1' ! jpegenc ! filesink location=image01.jpeg
```


