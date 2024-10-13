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
Host PC side should be got board information for download mode, then you can issue commands to flash images in image folder which extract zip file one
B675-UBUNTU-2204-R001\AndroidTool\RKDevTool_Release_v2.84
UUU way

    Ubuntu host:
    $ cd <image folder>
    $ checking imx-image-full-wafer-imx8mp-<date>.rootfs.wic image file is exist
    $ sudo uuu -b emmc_all imx-boot-wafer-imx8mp-sd.bin-flash_evk imx-image-full-wafer-imx8mp-<date>.rootfs.wic

    Note that if your image was compiled by host PC, please extract the image inside the zst file first
    $ sudo apt install zstd
    $ zstd -d imx-image-full-wafer-imx8mp-20230926053708.rootfs.wic.zst 
    imx-image-full-wafer-imx8mp-20230926053708.rootfs.wic.zst: 8049913856 bytes