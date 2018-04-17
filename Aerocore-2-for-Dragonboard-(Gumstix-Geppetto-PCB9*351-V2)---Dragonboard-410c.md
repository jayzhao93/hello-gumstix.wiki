[CSI0CSI1connection]:https://drive.google.com/uc?export=download&id=1mBTSX3BOvVuXx213ZbPycV1IvrNaF0P4
[Desktopimage]:https://gumstix-yocto.s3.amazonaws.com/2018-04-09/dragonboard-410c/morty/gumstix-xfce-image-dragonboard-410c.sdcard.xz
[DBcamerascript]:https://drive.google.com/uc?export=download&id=1XQAiTF1gGlmjgFAIcayhgns2ZRnTGVLO

## Aerocore 2 for Dragonboard (Gumstix Geppetto PCB9*351 V2) + Dragonboard 410c
### How to connect the ...
***
#### Cameras

On this board, there are two CSI (camera) connectors shown with a red square on the above picture CSI0 and CSI1.

![alt text][CSI0CSI1connection]

Notice, make sure connect the **both** OV5640 camera with the correct orientation as shown above. There is also an arrow next to each of the connector indicate the direction of the camera module.
#### COM (dragonboard 410c back connector)
Snap a dragonboard 410c on the back of the board.
#### Power
There are two choice to power up the Aerocore, either connect the power connector on the aerocore, or power up the dragonboard through the on board power barrel.
#### Console/Touchscreen/HDMI
To have the **Console**, connect the USB-B connector locate at the top-left corner of the board (orientation refers to the picture above), also labeled as “96 CONSOLE”.

To have the **Touchscreen**, connect the ribbon cable like the picture shown below **TODO**.

Since Gumstix have a DSI touch screen available and the device tree is setup to connect the DSI port to the DSI connector instead of the HDMI. So, sadly, HDMI is not working with the Gumstix Yocto Image

To have the **HDMI**, modify the device tree, to disable the DSI touch screen node, and enable the dsi0_out connect to hdmi bridge, build new device tree
### Software (SD card)
***
To prepare a SD card for the dragonboard, at Gumstix, we offer a **ddable desktop image**:

Download 
[HERE][Desktopimage]

Extract the file and simply run when you have a SD card (minimum 2G) plugged in your host machine:
```
$ sudo dd if=<name of the image.rpi-sdimg> of=<location of the SD card> bs=4M && sync
```
Note: change ```<name of the image.rpi-sdimg>``` accordingly, ex: gumstix-xfce-image-raspberrypi-cm3.rpi-sdimg

Note: change ```<location of the SD card>``` according to your machine, ex: /dev/sdx

Note: To enable SD card boot, turn on the “SD BOOT” at S6 locate at the back of the dragonboard
### Script
***
After boot up either with the console or desktop, login as "root"
##### Download Method 1: 
Download the script to test the cameras on your console:
```
$ wget "https://drive.google.com/uc?export=download&id=1XQAiTF1gGlmjgFAIcayhgns2ZRnTGVLO" -O cam0_cam1_gstreamer_h264_stream_dragonboard.sh
```
##### Download Method 2:
Download the script Download [HERE][DBcamerascript]

##### Run the script
Now, run the script as below and follow the instruction in console:
```
$ ./cam0_cam1_gstreamer_h264_stream_dragonboard.sh
```
This script is an example gstreamer code that have options to use either one of the camera or both cameras with H264 encoding and UDP stream.

