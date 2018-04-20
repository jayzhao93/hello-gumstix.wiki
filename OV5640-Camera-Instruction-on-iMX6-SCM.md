[CSIconnection]:https://drive.google.com/uc?export=download&id=1vyKPFu8BgeGpqH6Xhzu3Ekiuhyc4vJnT
[Desktopimage]:https://gumstix-yocto.s3.amazonaws.com/2018-04-14/imx6dqscm-1gb-gumstix/morty/gumstix-xfce-image-imx6dqscm-1gb-gumstix.sdcard.xz
[imx6camerascript]:https://drive.google.com/uc?export=download&id=1ndR7syhLr5EsLt6IX10xOBQZJYg8criG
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

# OV5640 Camera Instruction on iMX6-SCM

## Gumstix Hardware Involved
#### [OV5640 CSI-2 Test Board] Created by [Geppetto]
#### [KaiLapTech OV5640-V4320]
## Get Software Ready - Prepare a SD card
To prepare a SD card for the iMX6, at Gumstix, we offer a **ddable desktop image**:

Download 
[HERE][Desktopimage] (contact support@gumstix.com for more recent image)

Extract the file and simply run when you have a clean SD card (minimum 4G) plugged in your host machine:
```
$ sudo dd if=<name of the image.sdcard> of=<location of the SD card> bs=4M && sync
```
Note: change ```<name of the image.sdcard>``` accordingly, ex: gumstix-xfce-image-imx6dqscm-1gb-gumstix.sdcard

Note: change ```<location of the SD card>``` according to your machine, ex: /dev/sdX

Note: To enable SD card boot, turn on the “SD BOOT” at S6 locate at the back of the dragonboard, and slide the SD card into the SD card slot on the iMX6 SCM board

This might take a while, so let's start to connect the hardware together!
## How to connect?

### Connect Cameras

On this board, there are one CSI (camera) connectors shown below, connect it with one of our OV5640 camera module sale at Gumstix.

![][CSIconnection]

### Connect HDMI

Connect a HDMI monitor with the HDMI port on the board labeled as "NXP SCM HDMI" (refer to above image)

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
$ wget "https://drive.google.com/uc?export=download&id=1ndR7syhLr5EsLt6IX10xOBQZJYg8criG" -O cam_gstreamer_h264_stream_imx6scm.sh
$ chmod 777 cam_gstreamer_h264_stream_imx6scm.sh
```
#### Method 2:
Download the script [HERE][imx6camerascript]

### Run the script
Now, run the script as below and follow the instructions in the console:
```
$ ./cam_gstreamer_h264_stream_imx6scm.sh
```
This script is an example of gstreamer code that use OV5640 camera with H264 encoding and UDP stream over Internet.

## Other Camera Test "gstreamer" Commands
### Capture one image

Run following to capture an image:
```
gst-launch-1.0 -v imxv4l2videosrc num-buffers=1 imx-capture-mode=5 device=/dev/video1 ! 'video/x-raw,width=1920,height=1080,format=I420,framerate=15/1' ! jpegenc ! filesink location=image01.jpeg
```



