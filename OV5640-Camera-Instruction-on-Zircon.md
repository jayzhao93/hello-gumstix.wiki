[CSIconnection]:https://drive.google.com/uc?export=download&id=16VQVhcyOWQktukk6pU3lw9P5X2QrYL6A
[Desktopimage]:https://drive.google.com/uc?export=download&id=1oP1155Lys49jUnnBL2BguQYLzvhjwpDd
[imx6camerascript]:https://drive.google.com/uc?export=download&id=1ndR7syhLr5EsLt6IX10xOBQZJYg8criG
[KaiLapTech OV5640-V4320]:https://store.gumstix.com/cameras-displays-gps/cameras/klt-ov5640.html
[connectwifidesktop]:https://drive.google.com/uc?export=download&id=1wQaEA5u9SfyQmCFenQMvm9WTe1Mk_LPE
[Geppetto]:https://geppetto.gumstix.com
[OV5640 CSI-2 Test Board]:https://geppetto.gumstix.com/#!/design/2077
[5V/3.5A US Power Adapter]:https://store.gumstix.com/accessories/wall-adapters/5v35a-us-power-adapter.html
[Zircon]:https://store.gumstix.com/zircon.html
[u-boot.imx]:https://drive.google.com/uc?export=download&id=1WxHpUDVUizcLhA9rJTzTEkS3fm2WKEY6
[Expansion Board Selection at Gumstix]:https://store.gumstix.com/development-boards/intel-joule-module.html

# OV5640 Camera Instruction on Zircon

## Gumstix Hardware Involved
#### [Zircon] - Intel Joule Replacement
#### [KaiLapTech OV5640-V4320]
#### [Expansion Board Selection at Gumstix] built by [Geppetto]
## Get Software Ready
To prepare a image for Zircon, at Gumstix, we offer a **ddable desktop image**:

Download [HERE][Desktopimage] (contact support@gumstix.com for more recent image)
### Method 1: Prepare a SD Card
Extract the file and simply run when you have a clean SD card (minimum 4G) plugged in your host machine:
```
$ sudo dd if=<name of the image.sdcard> of=<location of the SD card> bs=4M && sync
```
Note: change ```<name of the image.sdcard>``` accordingly, ex: gumstix-xfce-image-imx6dqscm-1gb-gumstix.sdcard

Note: change ```<location of the SD card>``` according to your machine, ex: /dev/sdX

To use SD card, slide the SD card into the SD card slot.

To boot up with SD card, connect USB into both "CONSOLE" and "Type-C port"

Open a terminal (We call this "**Terminal A**"), clone ```imx_usb_loader``` and go into the ```imx_usb_loader``` folder and build, run:
```
$ git clone git@github.com:boundarydevices/imx_usb_loader.git
$ cd imx_usb_loader
$ make
$ wget "https://drive.google.com/uc?export=download&id=1WxHpUDVUizcLhA9rJTzTEkS3fm2WKEY6" -O u-boot.imx
```
Or, download ```u-boot.imx``` [HERE][u-boot.imx].

Open a new terminal, connect to "CONSOLE" (We call this "**Terminal B**")
```
$ sudo screen /dev/ttyUSB0 115200
```

Power up the board while press and holding the "DNX" button (located at the back of the board) to boot up in DNX/Serial mode, release the button after the LEDs lights up.

Then, run imx loader in **Terminal A**:
```
$ sudo ./imx_usb u-boot.imx
```
Note: The loader only need to run one time, to load the u-boot.imx file.

The u-boot should be running now on **Terminal B**, run:
```
$ setenv mmcdev 0
$ setenv mmcroot /dev/mmcblk1p2 rootwait rw
$ boot
```


### Method 2: Flash the On-board EMMC on Zircon
Connect USB into both "CONSOLE" and "Type-C port"

Open a terminal (We call this "**Terminal A**"), clone ```imx_usb_loader``` and go into the ```imx_usb_loader``` folder and build, run:
```
$ git clone git@github.com:boundarydevices/imx_usb_loader.git
$ cd imx_usb_loader
$ make
$ wget "https://drive.google.com/uc?export=download&id=1WxHpUDVUizcLhA9rJTzTEkS3fm2WKEY6" -O u-boot.imx
```
Or, download ```u-boot.imx``` [HERE][u-boot.imx].

Open a new terminal, connect to "CONSOLE" (We call this "**Terminal B**")
```
$ sudo screen /dev/ttyUSB0 115200
```

Power up the board while press and holding the "DNX" button (located at the back of the board) to boot up in DNX/Serial mode, release the button after the LEDs lights up.

Then, run imx loader in **Terminal A**:
```
$ sudo ./imx_usb u-boot.imx
```
Note: The loader only need to run one time, to load the u-boot.imx file.

The u-boot should be running now on **Terminal B**, run:
```
$ ums 0 mmc 2
```
You should see a spinning line like this "|" "\\" "/"

You should now have a /dev/sdX drive on your computer.

Extract the image file you download from previous step and run:
```
$ sudo dd if=<name of the image.sdcard> of=<location of the SD card> bs=4M && sync
```
Note: change ```<name of the image.sdcard>``` accordingly, ex: gumstix-xfce-image-imx6dqscm-1gb-zircon.sdcard

Note: change ```<location of the SD card>``` according to your machine, ex: /dev/sdX

This will take a while but it'll finish.  When the dd command is done, press "CTRL-C" in **Terminal B**.

Finally, boot up the board with EMMC, run in u-boot:
```
$ run mmcboot
```
## How to connect?

### Connect Cameras

On this board, there are one CSI (camera) connectors shown below, connect it with one of our OV5640 camera module sale at Gumstix.

![][CSIconnection]

## Camera Test Script
After a successful boot up, login as "**root**".

To use the testing script, first, you need to have Internet access.
### Connect to the Internet
#### Ethernet
The one way to have Internet is through a USB to Gigabit Ethernet Adapter. 
#### Wi-Fi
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

