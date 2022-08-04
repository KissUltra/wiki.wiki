**DJI Root Hack**

### _Disclaimer: Use it on YOUR OWN risk. We are NOT RESPONSIBLE for any damages to your DJI devices caused by this hack._

WTFOS-configurator officially only supports rooting on **V01.00.0606** firmware!

It is compatible with:
- DJI Air Unit
- DJI Air Unit Lite a.k.a. Caddx Vista a.k.a. Runcam Link
- DJI FPV Goggles V1
- DJI FPV Goggles V2
- V2 Goggles

On V2 Goggles you must flash V01.00.0606 from DIY mode a.k.a. DJI HD FPV System mode using assistant in order to be able to root.
Following that, if you own and use the DJI FPV Drone, you may wish to use the free Dronehacks firmware flasher to upgrade to V01.02.0001 obtained from Dank DroneDownloader.
For best compatibility prior to installing wtfos. If you upgrade at a later time, simply re-install wtfos.

**Prerequisites**

Install DJI Assistant V2 for FPV

https://www.dji.com/downloads/softwares/dji-assistant-2-dji-fpv-series

This will install the drivers so Windows knows how to interact with the devices when they are plugged in via USB. After running the installer, you don't need to actually run DJI Assistant unless you need to upgrade your firmware to the supported version.


**Steps:**

1. Remove SD card from googles, plug in goggles to USB, power on.

2. Navigate to https://testing.fpv.wtf/ Click Root, follow prompts.

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/root1.png" alt="root1.png" width="400">

<br/>
<br/>

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/root.png" alt="root.png" width="400">

3. Navigate to https://testing.fpv.wtf/ Run install wftos, follow prompts.

4. Go to Package Manager.

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/manager.png" alt="manager.png" width="400">

5. Install the package **MSP OSD**.

6. Plug in air unit/lite to USB, power on.

7. Navigate to https://testing.fpv.wtf/ Run install wftos.

8. Go to Package Manager Install the package **MSP OSD**.

9. Plug Kiss Ultra FC into usb, connect to Web Gui got to Adnavced Tab.

10. Select **DJI-MSP** on the serial AU connected to.

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/serial.png" alt="serial.png" width="400">

11. Select canvas mode **DJI Canvas**.

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/msp-osd.png" alt="msp-osd.png" width="400">

- Confirm that everything is working:
  - Turn on goggles (without them being plugged in via USB)
  - Turn on air unit (as always, make sure it has a fan blowing over it while on the bench or it will eventually overheat.)
  - Once DJI OSD is running, press and hold goggles' Back button for 5 seconds (beyond when the display changes images.)
  - In a moment, the Kiss Ultra OSD should appear.

12. Repeat steps 6 - 11 for all air units/flight controllers with which you want to use MSP OSD.

13. Install Fonts on DJI Gooles. Download the latest fonts package from https://github.com/bri3d/mcm2img/releases/download/latest/mcm2img-fonts.tar.gz

14. Open the archive an navigate to folder ardupilot.

15. Copy Files clarity.bin clarity_2.bin clarity_hd.bin clarity_hd_2.bin to the root folder of your DJI Googles.

16. Rename the files to font - so you should have four files: font.bin, font_2.bin, font_hd.bin, font_hd_2.bin.

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/font.png" alt="font.png" width="400">

17. Unplug USB, if connected.

18. Restart msp-osd by cycling to the DJI OSD and back using the BACK button.

Now you can edit your OSD: [OSD Editor](https://github.com/KissUltra/wiki/wiki/OSD:-Editor)<br />

**Troubleshooting**

The rooting step for the goggles was successful, but I can't do anything after reconnecting.

There is a known issue (as of late July, 2022) where the root step can appear to be successful but some aspect of it does not let you do things with root privileges. You can try running the margarine exploit instead, after which you should be unblocked from doing root-y things.
This has another prerequisite of node.js: https://nodejs.org/

Steps to run the exploit are here:
https://github.com/fpv-wtf/margerine#tldr

**Developers:**
- https://github.com/fpv-wtf/wtfos
- https://github.com/mavenius/margerine
- https://github.com/bri3d/msp-osd

**Credits**
- https://github.com/Banhammer1919
