# Instructions for Caspa and Tiny Caspa Cameras Instructions on Overo COMs and Poblano

## Hardware
#### [Overo COMs]
#### [Overo Expansion Boards] created by [Geppetto]
#### [Poblano 43C]
#### [Tiny Caspa 0.3MP 27-pin Camera Board]
#### [Caspa™ FS]
#### [Caspa™ VL]
## Software
Follow Instructions [HERE][Gusmtix Getting Started] to get a working image base on what platform you are running.

## Connections
### Connect Camera
Connect either Caspa camera or Tiny Caspa camera using ribbon cable provided as shown below:
![][caspa camera connection]
### Connect Internet
Depends on what module you are running, you have three options:
#### Ethernet Cable Port
#### USB to Gigabit Ethernet Adapter
#### Wi-fi
Power up the board, after boot at console, login as "`root`", run
```
$ nano /etc/wpa_supplicant/wpa_supplicant_wlan0.conf
```
Then, edit your "`ssid(network name)`" and "`psk(network password)`".

Press `Ctrl+O` to save and `Ctrl+X` to exit.
## Camera Testing Scripts
Clone the repo for our caspa camera source file, in there we have script `mt9v032_stream.sh` and `ov7692_stream.sh` that runs on the board, it will detect if `gstreamer` is installed or not, setup the pipelines and ask what IP address you want to stream to.
```
$ git clone TODO
# Run the following if you have a caspa camera connected
$ chmod 777 mt9v032_stream.sh
$ ./mt9v032_stream.sh
# Run the following if you have a caspa camera connected
$ chmod 777 ov7692_stream.sh
$ ./ov7692_stream.sh
```
On the host machine, run `camera_host.sh`. Again, it will detect if `gstreamer` is installed. If everything is working, you will see the video in the pop-up window.
```
$ git clone TODO
$ chmod 777 camera_host.sh
$ ./camera_host.sh
```

[Overo COMs]:https://store.gumstix.com/coms/overo-coms.html
[Overo Expansion Boards]:https://store.gumstix.com/development-boards/overo-expansion.html
[Geppetto]:https://geppetto.gumstix.com
[Tiny Caspa 0.3MP 27-pin Camera Board]:https://store.gumstix.com/cameras-displays-gps/cameras/tiny-caspa.html
[Caspa™ FS]:https://store.gumstix.com/cameras-displays-gps/cameras/caspa-fs.html
[Caspa™ VL]:https://store.gumstix.com/cameras-displays-gps/cameras/caspa-vl.html
[Poblano 43C]:https://store.gumstix.com/catalogsearch/result/?q=+poblano
[Gusmtix Getting Started]:https://www.gumstix.com/support/getting-started/
[caspa camera connection]:https://drive.google.com/uc?export=download&id=1i3Etwl8zEKI6NKo7QzQko1KmTB_KwtbG

