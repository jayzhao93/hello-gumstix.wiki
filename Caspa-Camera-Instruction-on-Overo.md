Get Caspa camera to work on Gumstix Overo

Make sure the camera is securely connected and you have access to the internet.
On overo, launch mt9v032_stream.sh. The script will detect if Gstreamer is installed or not, setup the pipelines and ask what IP address you want to stream to.
On the machine you want to see the video. Launch camera_host.sh. Again, it will detect if Gstreamer is installed. If everything is working, you will see the video in the pop-up window.

FAQ
v4l2src not found?
You need to install gstreamer1.0-plugins-good. Run “sudo apt-get install gstreamer1.0-plugins-good”
