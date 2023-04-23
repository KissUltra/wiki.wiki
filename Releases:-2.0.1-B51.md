# FW 2.0.1-B51

## Adaptive Filter Changes

I think most fancy feature to this release is added motor rpm information to the adaptive filter math.
Motor RPMs will be taken from DSHOT Telemetry if its present (don't confuse it with BeDirectional DSHOT, its not the same thing!).
To enable telemetry, you (unfortunately) have to connect esc telemetry wire and set Serial 5 port function and ESC Telem/One Wire. 
In theory it should work on ANY DSHOT capable ESC, but some rare BlHeli ESCs just dont have that wire (Some HW ESC i think).

Don't worry, if you don't wanna put telemetry wire back to your quad, ultra will just skip this addition automatically. But it is
highly beneficial to do so. You can check if you have RPM information in data output graphs.

Having this addition allows some pilots even lower LPF filter levels without any bad side effect, and even flies better
on less then perfect props :)

As side effects, you will be able to see esc info in ULTRA oSD and GUI :)

Known bugs: On some blhelis, you will loose telemetry feed after entering ESC flasher page. Its a blheli bug on ATxxx cpus,
and was fixed (Thank you sskaug) and will be soon released.

## Voltage/Current Sensors







