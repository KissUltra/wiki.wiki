### Recommended ESC settings

https://github.com/bitdump/BLHeli
* 32.8.3 is recommended for the new code for variable pwm using eRPM instead of throttle
  * if your esc is only capable of 48khz, lock both high and low at 48khz..  
  * if your esc is capable of higher than 48khz, put the low pmw at 48khz and the **high pwm at by rpm**.

# TEKKO F4 65A ESC BLH32 FW INFO

Update: please flash to the latest 32.8.3 testcode; version 32.8.2 shown below for illustrative purposes.

Update: I recently (Dec. '21/Jan. '22) purchased Tekko F4 65As which came flashed with "4-in-1_G_Multi" firmware. If you're unsure which firmware version your ESCs have, open up BLH32 Configurator, plug in lipo, select proper COMM port, click Connect, then click Read Setup, and BLH32C will indicate the firmware name and version. Alternatively, you could just download all Tekko hex files and place them in your BLHeli32_HexFiles folder, then click on the ESC Flash tab, where the drop-downs should pre-select the latest, correct hex file, so all you'd need to do is click Flash Selected ESCs, and it would flash all selected ESCs at once.

BLH 32.8.2 hex and settings for Tekko32 F4 65A Metal ESCs:

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/Tekko32_F4_65A_BLH_32.8.2_Settings.png" alt="BLHeli ESC Settings"><br/><br/>
<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/Tekko32_F4_65A_BLH_32.8.2_Hex.png" alt="BLHeli ESC Settings"><br/>

https://github.com/bitdump/BLHeli/releases