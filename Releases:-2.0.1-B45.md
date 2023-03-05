# FW 2.0.1-B45

## HD OSD Mirror

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/hd_mirror.png" alt="HD Mirror" width="800">

New HD OSD mirror has been added to the GUI. Its full copy of your HD screen, so no more need to 
overcook your air units when you want to edit osd or do whatever you want. The size of the mirror
reflects available resolution of your HD system, so you can utilize all real estate of it. You dont 
have to do anything, its fully automatic. Keep in mind, mirror reflects canvas of the OSD, not actual 
display of the googles its rendered on. For example, if you fly 4:3 mode of dji, osd still will be 16:9!

Of course, is possible to emulate 4:3 mode in the GUI.



## MSP Fast Serial Baudrate

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/fast_msp.png" alt="Fast MSP" width="800">

This firmware supports twice faster serial communications bettween ultra and air unit.

At the moment, 2 systems support it:

* DJI WTF

You have to enable it by opening CLI of WTF gui on the air unit and executing following command (copy paste it):

            package-config set msp-osd fast_serial true && package-config apply msp-osd
            

* HD0 (coming soon, but binaries for VTX available on the github). HD0 does automatic baudrate selection. 
Use it on your own risk!

FYI default baudrate is 115200... Fast is 230400.

<a href="https://github.com/ligenxxxx/hdzero-vtx/actions/runs/4162748158">DOWNLOAD HD0 Fast MSP Firmwares</a>


## Transparent HD Fonts

In B45 you have possibility to use transparent fonts. It works now on DJI MSP and HD0. Walksnail coming soon (bug in custom fonts).
HD0 technically CANNOT DO any trasparency, but i found nice way to trick it ;) This settings available in the ULTRA SETUP tool
and only works if extended HD fonts are used.

<img src="https://raw.githubusercontent.com/wiki/KissUltra/wiki/images/trasnparent_hd.png" alt="Transparent fonts" width="800">

You can get new fonts here:

<a href="https://raw.githubusercontent.com/wiki/KissUltra/wiki/downloads/ULTRA_FONTS_B45.zip">Download ULTRA B45 fonts</a>
