# Ubuntu 22.04 LTS Instruction for the CUBE-RK3588

![](https://img.shields.io/badge/Release-v4.0-green.svg)
![](https://img.shields.io/badge/License-GPL3.0-orange.svg)

****
## Software Specifications
|Feature||
|---|---|
|System|Ubuntu 22.04 LTS|
|Display|Gnome Desktop 42.9 <br> X11 framework 1.21.1.4<br> GPU acceleration Mesa-23.0.0 (Panfrost 3.3) <br> VPU Gstreamer 1.20.3|
|Browser|Chromium-x11 114.0.5735.35 |
|Wireless|WiFi6 STA/AP mode <br> Bluetooth BR/EDR<br> Bluetooth LE|
|Nerual Network|NPU with RKNN:Tensorflow-Lite|
|Featured functions|apt-get source list, libgpiod|
|Video support format|MP4, AVI, MKV, WEBM, 3gp|
|Audio support format|WAV, MP3, AAC|
|U-boot|2017.09|
|Kernel|5.10.160|


****
## Flashing images

Press the download link of demo image from Ubuntu zone, Or compiled our source code from github to generate image file.

### Step 1
Extract the zip file of the archive.

### Step 2
Preparing a USB type-C cable, connect to the target board from host PC.
  
### Step 3
Reboot into "Serial Download Mode" (In Rockchip world, it called MASKROM mode): press `SW1` download key and plug-in the power adapter, then board will go to MASKROM Mode.

### Step 4
Open the windows based flash tool as follows extracted path:
B675-UBUNTU-2204-R001\AndroidTool\RKDevTool_Release_v2.84\RKDevTool.exe

If Step3 has no any problem, flash tool will showing "Discover a MASKROM device".
Then click the label 'two' with red color as below picture and into "Update Firmware" page.

![image](https://github.com/user-attachments/assets/0c6e1f2c-6862-480d-8ef9-b9cba8a1665c)


### Step 5

Follows the steps with red color, click the "Firmware" to choose the target Ubuntu image file first, then click "Upgrade" to start flash the image to CUBE-RK3588, then observing the right side, waiting for flash progress reach to 100 percent, the flash tool will trigger reboot and the status will be chagned from MASKROM mode to normal mode, the board will auto boot into Ubuntu OS.

![image](https://github.com/user-attachments/assets/0a60ff1f-416c-4edb-b174-752eda914d60)

### Step 6

Note that first boot need config the username, password and time-zone relate information first, please connected HDMI1 first and start to set the information (HDMI1 is the one below on the board).
