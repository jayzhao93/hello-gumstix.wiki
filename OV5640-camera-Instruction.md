[CSI0CSI1connection]:https://drive.google.com/uc?export=download&id=1mBTSX3BOvVuXx213ZbPycV1IvrNaF0P4
[Desktopimage]:https://gumstix-yocto.s3.amazonaws.com/2018-04-09/dragonboard-410c/morty/gumstix-xfce-image-dragonboard-410c.sdcard.xz
[DBcamerascript]:https://drive.google.com/uc?export=download&id=1XQAiTF1gGlmjgFAIcayhgns2ZRnTGVLO
[gumstix-ov5640.dtsi]:https://drive.google.com/uc?export=download&id=1OST-i7YEL2dFJI9XOi923g5PxTiydT_X
[gumstix-dragonboard.dts]:https://drive.google.com/uc?export=download&id=1IRGN0gAe8RDCGcHbKh4gYdciXqLHcZ
[touchscreenribbonconnection]:https://drive.google.com/uc?export=download&id=1MxzTuzKVY6Ow0QLZNe9Zwv8ggt1N5Oa8
[DSIconnection]:https://drive.google.com/uc?export=download&id=1UqQDlGw09q8Ule2mU_YBv40ZpUbamQrk
[OSD 5.5" AMOLED DSI Touch Display]:https://store.gumstix.com/cameras-displays-gps/displays/osd-55-dsi-display.html
[Aerocore 2CD for Dragonboard 410C]:https://store.gumstix.com/aerocore-2cd-for-dragonboard.html
[KaiLapTech OV5640-V4320]:https://store.gumstix.com/cameras-displays-gps/cameras/klt-ov5640.html
[connectwifidesktop]:https://drive.google.com/uc?export=download&id=1wQaEA5u9SfyQmCFenQMvm9WTe1Mk_LPE
[Geppetto]:https://geppetto.gumstix.com

# OV5640 Camera Instruction  on Aerocore 2CD for Dragonboard 410C (Gumstix Geppetto PCB9*351 V2)

## Gumstix Hardware Involved
#### [Aerocore 2CD for Dragonboard 410C] Created by [Geppetto]

#### [OSD 5.5" AMOLED DSI Touch Display]
#### [KaiLapTech OV5640-V4320]
## Get Software Ready - Prepare SD card
To prepare a SD card for the dragonboard, at Gumstix, we offer a **ddable desktop image**:

Download 
[HERE][Desktopimage] (contact support@gumstix.com for more recent image)

Extract the file and simply run when you have a clean SD card (minimum 4G) plugged in your host machine:
```
$ sudo dd if=<name of the image.sdcard> of=<location of the SD card> bs=4M && sync
```
Note: change ```<name of the image.sdcard>``` accordingly, ex: gumstix-xfce-image-dragonboard-410c.sdcard

Note: change ```<location of the SD card>``` according to your machine, ex: /dev/sdX

Note: To enable SD card boot, turn on the “SD BOOT” at S6 locate at the back of the dragonboard, and slide the SD card into the SD card slot on Dragonboard 410c

This might take a while, so let's start to connect the hardware together!
## How to connect?

### Connect Cameras

On this board, there are two CSI (camera) connectors shown with a red square in the picture below are CSI0 and CSI1.

![][CSI0CSI1connection]

#### Option 1: Connect Two Cameras (Default) (Recommended for new users) 
Notice, make sure connect the **both** OV5640 cameras with the correct orientation as shown above. There is also an arrow next to each of the connectors to indicate the direction of the camera module.
#### Option 2: Connect One Camera (For advanced users)
******ignore Option 2 if you choose Option 1***

Since the kernel device tree is preset to probe both of the cameras, the camera subsystem on dragonboard would fail if only one camera module is detected. 

To make it work with one camera, modify the device tree. Basically, disable one of the nodes you are not using.

First, to compile a device tree, the easiest way I found is build the kernel following the instructions [here](https://github.com/gumstix/yocto-manifest). Then set up the repo use **steps 1 to 4** and remember to change the ```MACHINE``` name to "```dragonboard-410c```" in ```.../build/conf/local.conf```.

To build the kernel source, run
```
$ bitbake virtual/kernel
```

After it is finished, in ```.../build/tmp/work-shared/dragonboard-410c/kernel-source/arch/arm64/boot/dts/qcom/``` [gumstix-ov5640.dtsi], 
``` 
Disable the corresponding connector node (either the camera_J19 or camera_J20) by:
	Set the 
		camera_JXX@XX {
			status = "ok";
	to
		camera_JXX@XX {
			status = "disable";
```
After, modify this file, save it, and compile/build it again.
```
$ bitbake -fc compile virtual/kernel
$ bitbake virtual/kernel
```
After it is finished, this file is located at```.../build/tmp/deploy/images/dragonboard-410c/boot-dragonboard-410c.img``` which is the boot image that you get to load into the boot partition of SD card.

To load it, set the boot-dragonboard-410c.img to SD card boot mode.
```
$ sudo apt-get update
$ sudo apt-get install abootimg
$ abootimg -u boot-dragonboard-410c.img -c "cmdline=root=/dev/mmcblk1p9 rw rootwait console=ttyMSM0,115200n8"
```
Put the new modified device tree into the flashed SD card.
```
$ sudo dd if=boot-dragonboard-410c.img of=/dev/sdX7 && sync
```
Note: /dev/sdX7 is the boot partition of the SD card, notice, change "X" according to the SD card address on your host machine.

### Connect COM (dragonboard-410c back connector)
Snap a dragonboard-410c on the back of the board, connect and align both the high speed connector and low speed connector.

### Connect Console/Touchscreen/HDMI
###### To have the **Console**
Connect the USB-B connector located at the top-left corner of the board (orientation refers to the picture above), also labeled as “96 CONSOLE”.

###### To have the **Touchscreen**
Connect the ribbon cable like the picture shown below.
![][touchscreenribbonconnection]
![][DSIconnection]
###### To have the **HDMI**
Since Gumstix has a DSI touch screen available and the device tree is setup by default to connect the DSI port instead of the HDMI. So, sadly, HDMI is not working with the Gumstix Yocto Image.

To enable the HDMI, modify the device tree with the following instructions, then build the new device tree.

First, to compile a device tree, the easiest way I found is build the kernel following the instructions [here](https://github.com/gumstix/yocto-manifest). Then set up the repo use **steps 1 to 4** and remember to change the ```MACHINE``` name to "```dragonboard-410c```" in ```.../build/conf/local.conf```.

To build the kernel source, run
```
$ bitbake virtual/kernel
```

After it is finished, in ```.../build/tmp/work-shared/dragonboard-410c/kernel-source/arch/arm64/boot/dts/qcom/``` [gumstix-dragonboard.dts], 
``` 
/dts-v1/;

#include "apq8016-sbc.dtsi"
#include "gumstix-ov5640.dtsi"
//#include "gumstix-amoled.dtsi"

```
Simply, comment out the ```//#include "gumstix-amoled.dtsi"```. This would disable the touchscreen and enable the HDMI.

After, modify this file, save it, and compile/build it again.
```
$ bitbake -fc compile virtual/kernel
$ bitbake virtual/kernel
```
After it is finished, this file is located at```.../build/tmp/deploy/images/dragonboard-410c/boot-dragonboard-410c.img``` which is the boot image that you get to load into the boot partition of SD card.

To load it, set the boot-dragonboard-410c.img to SD card boot mode.
```
$ sudo apt-get update
$ sudo apt-get install abootimg
$ abootimg -u boot-dragonboard-410c.img -c "cmdline=root=/dev/mmcblk1p9 rw rootwait console=ttyMSM0,115200n8"
```
Put the new modified device tree into the flashed SD card.
```
$ sudo dd if=boot-dragonboard-410c.img of=/dev/sdX7 && sync
```
Note: /dev/sdX7 is the boot partition of the SD card, notice, change "X" according to the SD card address on your host machine.

### Connect Power
There are two choices to power up the Aerocore, either connect the power connector on the Aerocore, or power up the dragonboard through the on-board power barrel.

Let's power it up, with the SD card you prepared and have some fun!
## Camera Test Script
After boot up either with the "96 CONSOLE" or "HDMI/Touchscreen", login as "**root**".

To use the testing script, first, you need to have Internet access.
### Connect to the Internet
#### Ethernet
The easiest way to have Internet is through a USB to Gigabit Ethernet Adapter. 
#### WIFI
Simply, just run: 
```
nmcli device wifi connect <Your Network Name> password <Your Network Password>
```
Note: Change ```<Your Network Name>``` and ```<Your Network Password>``` accordingly.

You also can follow the GIF below to set up the WIFI:

![][connectwifidesktop]

### Download the Script
#### Method 1: 
Download the script to test the cameras on your console:
```
$ wget "https://drive.google.com/uc?export=download&id=1XQAiTF1gGlmjgFAIcayhgns2ZRnTGVLO" -O cam0_cam1_gstreamer_h264_stream_dragonboard.sh
$ chmod 777 cam0_cam1_gstreamer_h264_stream_dragonboard.sh
```
#### Method 2:
Download the script [HERE][DBcamerascript]

### Run the script
Now, run the script as below and follow the instructions in the console:
```
$ ./cam0_cam1_gstreamer_h264_stream_dragonboard.sh
```
This script is an example of gstreamer code that has options to use either one of the cameras or both cameras with H264 encoding and UDP stream over Internet.


## Debug Instructions
### Check if two or one cameras get probed properly
Run command below to display the entities of the GPU source.
```
$ media-ctl -p -d /dev/media1
```
If you have two cameras connected properly, it should display something that looks like this:
```
...
- entity 46: msm_vfe0_pix (2 pads, 3 links)
             type V4L2 subdev subtype Unknown flags 0
             device node name /dev/v4l-subdev9
	pad0: Sink
		[fmt:UYVY2X8/1920x1080 field:none
		 compose.bounds:(0,0)/1920x1080
		 compose:(0,0)/1920x1080]
		<- "msm_ispif0":1 []
		<- "msm_ispif1":1 []
	pad1: Source
		[fmt:UYVY2X8/1920x1080 field:none
		 crop.bounds:(0,0)/1920x1080
		 crop:(0,0)/1920x1080]
		-> "msm_vfe0_video3":0 [ENABLED,IMMUTABLE]

- entity 49: msm_vfe0_video3 (1 pad, 1 link)
             type Node subtype V4L flags 0
             device node name /dev/video3
	pad0: Sink
		<- "msm_vfe0_pix":1 [ENABLED,IMMUTABLE]

- entity 87: ov5640 1-0074 (1 pad, 1 link)
             type V4L2 subdev subtype Sensor flags 0
             device node name /dev/v4l-subdev10
	pad0: Source
		[fmt:UYVY2X8/1920x1080 field:none
		 crop:(0,0)/1920x1080]
		-> "msm_csiphy1":0 [ENABLED,IMMUTABLE]

- entity 89: ov5640 1-0076 (1 pad, 1 link)
             type V4L2 subdev subtype Sensor flags 0
             device node name /dev/v4l-subdev11
	pad0: Source
		[fmt:UYVY2X8/1920x1080 field:none
		 crop:(0,0)/1920x1080]
		-> "msm_csiphy0":0 [ENABLED,IMMUTABLE]


```
Note: If you can see ```entity 87: ov5640 1-0074``` (CSI1 connector) and ```entity 89: ov5640 1-0076``` (CSI0 connector), it means the corresponding cameras got probed properly.
## Other Camera Test "gstreamer" Commands
### Capture one image
Set up the pipeline:
```
media-ctl -d /dev/media1 -l '"msm_csiphy0":1->"msm_csid0":0[1],"msm_csid0":1->"msm_ispif0":0[1],"msm_ispif0":1->"msm_vfe0_pix":0[1]'
```
Note: in the command below, change ```"ov5640 1-0076"``` value according to which camera you want to capture or you have connected. As mentioned in the Debug Instruction,```entity 87: ov5640 1-0074``` (CSI1 connector) and ```entity 89: ov5640 1-0076``` (CSI0 connector)
```
media-ctl -d /dev/media1 -V '"ov5640 1-0076":0[fmt:UYVY2X8/1920x1080 field:none],"msm_csiphy0":0[fmt:UYVY2X8/1920x1080 field:none],"msm_csid0":0[fmt:UYVY2X8/1920x1080 field:none],"msm_ispif0":0[fmt:UYVY2X8/1920x1080 field:none],"msm_vfe0_pix":0[fmt:UYVY2X8/1920x1080 field:none compose:(0,0)/640x480],"msm_vfe0_pix":1[fmt:UYVY1_5X8/640x480 field:none]'
```


Then run following to capture an image:
```
gst-launch-1.0 -v v4l2src device=/dev/video3 num-buffers=1 ! 'video/x-raw,format=NV12,width=640,height=480,framerate=10/1' ! jpegenc ! filesink location=image01.jpeg
```

