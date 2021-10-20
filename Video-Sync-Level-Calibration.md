If you have flickering OSD or no OSD at all, you can perform "blind" video sync level calibration.

To start it, hold 2 sticks to the left down position for more the 10 seconds.

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/osd-calibration.png" alt="Video sync level calibration" width="400">

Ultra will perform auto sync level calibration. It will takes about 30 seconds. On completion, Ultra will beep and
save best calibration value.

Please reboot FC after that.

You can check your video sync level any time from Hardware Tools -> Video Sync Test tool.

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/osd-sync-test-menu.png" alt="Video Sync Test" width="400">

The test takes about 30 seconds, and video will flicker and disappear during that time.

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/osd-sync-test-progress.png" alt="Video Sync Progress" width="400">

At the end of the test, you will see result and 3 numbers... 

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/osd-sync-test-result.png" alt="Video Sync Result" width="400">

MIN   695 - minimal acceptable video sync level for your camera<br/>
CONF  800 - configured sync level<br/>
MAX   928 - maximum acceptable video sync level for your camera<br/>

Keeping configured video sync level at the center of the chart helps to keep osd in sync. But on some setups, moving it 25% up or
down also can improve osd stability. For most cameras values 750-800 are normal.

