**Knob Emulation / Virtual KNOB**

_Note from FedorCommander. This can be used as Virtual Knob also for other functions if your radio_
_does not have real knob. Big thanks to @theFPVGeek for making this setup and @EbrFPV for testing it._

The following instructions will create a virtual “pot/knob” on your Tango 2 transmitter 
(or any other transmitter if desired) using 2 momentary switches.

**NOTE**: Screen captures were from a TBS Mambo running FreedomTX.

**How to use virtual knob**:

**Turning Knob**: Use Right switch to increment up (turn up pot) and Left switch to increment down (turn down pot)
**Centering Knob**: Press Left switch + Right switch together to reset "pot/knob" to 0

<span style="color:red;">IMPORTANT NOTE IF USING EXPRESSLRS: You will need to change the switch mode to 
WIDE in the ExpressLRS Lua:
ExpressLRS Lua Script -> Switch Mode -> Wide</span>

**Virtual knob configuration**:

**Step1: Flight Mode (2/11)**:  Add Global Variable

**Step 1a**:  Select FM0

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/knob/image13.png" alt="image13.png" width="400">

**Step 1b**:  Select G1

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/knob/image14.png" alt="image14.png" width="400">

**Step 1c**: Change G1 settings as depicted

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/knob/image4.png" alt="image4.png" width="400">

**Step 2**: Mixes (4/11):  Assign channel to be used by the “knob”

**Step 2a**: Select Channel you will use as a knob.  In this example CH6 is used.

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/knob/image10.png" alt="image10.png" width="400">

**Step 2b**: Change Mixes settings as depicted

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/knob/image15.png" alt="image15.png" width="400">

**Step 2c**:  Should now have this in your Mixes

     NOTE: Channel will be unique to your setup

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/knob/image8.png" alt="image8.png" width="400">

**Step 3**: Outputs (5/11):  Add knob label

**Step 3a**: Select the related output channel.  In this example knob was previously created so yours screen will most likely NOT match this until steps are completed.

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/knob/image9.png" alt="image9.png" width="400">

**Step 3b**: Change values as depicted.  Note in this example CH6 is used and may be different depending on which channel you use.

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/knob/image3.png" alt="image3.png" width="400">

**Step 4**: Logical Switches (7/11):  Add knob reset/center switch

**Step 4a**: Select L01

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/knob/image17.png" alt="image17.png" width="400">

**Step 4b**: Select momentary switches in the activated position.

 - V1:  Press on RIGHT momentary button (in this example SF is the R momentary)
 - AND Switch: Press LEFT momentary button (in this example SE is the L momentary)
 -  Note the << that needs to be changed as well

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/knob/image18.png" alt="image18.png" width="400">

**Step 4c**: Validate.  Note SF & SE could be different depending on what your momentary is assigned.

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/knob/image2.png" alt="image2.png" width="400">

**Step 5**: Special Functions (8/11): Add LEFT (-1 increments), RIGHT (+1 increments), and Reset/Center  (May need to increase this to -5% or more if “dial” is too slow)

**Step 5a**:  Select each line one by one and configure following the proceeding steps

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/knob/image6.png" alt="image6.png" width="400">

Here are the values for each line.

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/knob/image11.png" alt="image11.png" width="400">

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/knob/image16.png" alt="image16.png" width="400">

**Step 5b**:  Setup Right Momentary Incremental Steps +

- Press RIGHT momentary
- Long press - - - and select Inc/Decrement
- Change value to +1% (May need to increase this to +5% or more if “dial” is too slow)
- Check box

**Step 5c**:  Setup Left Momentary Incremental Steps -

Press Left momentary
- Long press - - - and select Inc/Decrement
- Change value to -1% (May need to increase this to -5% or more if “dial” is too slow)
- Check box

**Step 5d**:  Create “return to zero” switch

- Select L01 “Switch”
- Change Adjust value to 0% (do NOT select Inc/Decrement)
- Check box

**Step 5e**:  Validate

- “+=” and “-=” will indicate increment/decrement used on the 1st & 2nd Special Functions.  
- inc/dec NOT used on 3rd Special Function
- Make sure boxes are checked to enable the special functions

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/knob/image12.png" alt="image12.png" width="400">

**Final Step**: Validate Output

- Turning Knob: Use Right switch to increment up (turn up pot) and Left switch to increment down (turn down pot)
- Centering the Knob: Press Left switch + Right switch together to reset "pot/knob" to 0

Go to output screen and observe output and function

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/knob/image7.png" alt="image7.png" width="400">

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/knob/image1.png" alt="image1.png" width="400">

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/knob/image5.png" alt="image5.png" width="400">


