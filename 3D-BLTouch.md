The BL/3D/CRTouch is an electronic probe that allows to correct the surface imperfections of the bed, that does not prevent you from doing the [**bed tramming**](https://github.com/mriscoc/Ender3V2S1/wiki/Bed-tramming-menu), but can help to do it very simple.

Place the BL/3D/CRTouch following this guide:
   
![](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/screenshots/BLTouch_position.png)  
Image from: https://www.antclabs.com/bltouch-v3

According with the image, the recommended **Z offset** should be approximately in the range of **-1 to -3**

The retracted push-pin of the probe must be higher than the tip of the nozzle,
and when the probe is deployed, the push-pin must be lower.
   
Connect 3DTouch/BLTouch to the 5pin Probe port on the Ender 3v2 board as
indicated on the image, **It is not necessary to disconnect the z-endstop**.   

![](https://marlin.crc.id.au/images/bltouch_hookup_ender3_v2.jpg)  
Image from https://marlin.crc.id.au

### Bad 3D/BL/CRTouch connection
If you can't home Z (see the video below) re-check the wires connections of the probe, specially the **white wire**.  

[![BLTouch_bad_connection](https://user-images.githubusercontent.com/2745567/180285415-fe12c26d-50dd-4f1a-bf82-5e71c8b48a34.jpg)](https://user-images.githubusercontent.com/2745567/180284071-e6979c6a-48ae-4463-9b30-bca0411bf4b7.mp4)

## Noozle to Probe Offset
The NOZZLE_TO_PROBE_OFFSET X and Y values are defined for the support:
<https://www.thingiverse.com/thing:4605354> use M851 or the
[**Probe Offset menu**](https://github.com/mriscoc/Marlin_Ender3v2/wiki/Probe-Offsets-menu)
on Advanced Settings to change according to your support, do not forget to save with M500.
For the indicated support the z-offset is about of -1.7 mm for the stock glass
bed and about of -3.5 for flex thin bed, but you need to adjust it according
to your setup.  

## Tutorials to get the z-offset: ##
The latest version of this firmware implements the Z Probe Wizard  
  
![](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/screenshots/z-probe-wizard.jpg)  

You can easily adjust the Z offset following these steps:
1. If you didn't do it before, level the bed with the leveling knobs, you can use the menu [Prepare/Bed tramming](https://github.com/mriscoc/Ender3V2S1/wiki/Bed-tramming-menu)
1. Go to menu Prepare / `Z Probe Wizard`
1. Choose `Move Z to Home`, the printer will do an auto home and move the nozzle to the center of the bed, then the nozzle will
   go down to the current 0 position.
1. Choose `Probe Z Offset` and set the correct value as usual (paper method)

Other methods to set the Z Offset can be found in these videos:  
  
* <https://www.youtube.com/watch?v=y_1Kg45APko>
* <https://www.webcarpenter.com/blog/162-3D-Print---How-to-calibrate-Z-offset-with-a-BLTouch-bed-leveling-probe-sensor>

## Enable Mesh level compensation  

Put in the **start Gcode script** of the slicer (Cura, Simplify, Prusaslicer, Superslicer, etc.) after the `G28` the commands:  
```gcode
G28 ; Home all axes
M420 S1 Z2 ; Use mesh level upto 2 mm
```
Z2 is for set fade height to 2, so leveling correction is active only the first 2mm. S1 enables the leveling system (only if a valid mesh exists in RAM), S0 disables the leveling system, more info in [Marlin Docs](https://marlinfw.org/docs/gcode/M420.html).

>  **Note**: if you have your printer connected to Octoprint, and you try to print a g-code with the `M420` without 
a valid mesh you can get an `M112` error. Please follow [this guide](https://github.com/mriscoc/Marlin_Ender3v2/wiki/Octoprint#error-handling)
to change the error handing in Octoprint.   

For UBL you can alternatively use these start G-codes after the `G28`:
```gcode
G28 ; Home all axes
G29 L0 ; load a valid mesh from slot 0
G29 A  ; active the UBL system
```
Verify that you don't have a `M501` in your start G-code script, that G-code will clear the UBL mesh data, so if you use M420 S1 to enable leveling you will have a mesh with all points in 0.

If the mesh level compensation is enabled while printing you can see the color change (from white to blue or red depending on your current icon set)
in the z-offset icon, in the most recent versions the icon background also blinks:   
![](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/screenshots/mesh-leveling-status.jpg)   

https://user-images.githubusercontent.com/2745567/210871760-1aff13d0-61ad-469f-b0fb-7bef22bbdac3.mp4

Some S1 users have accuracy problems with the CRTouch, 3DJurney has an [excellent guide for get a perfect first layer](https://www.printables.com/model/213992-perfect-1st-layers-ender-3-v2-ender-3s1-ender-3s1-).

   
## High speed mode video   
[![Watch the video](https://img.youtube.com/vi/qzYJC2AHbW8/maxresdefault.jpg)](https://youtu.be/qzYJC2AHbW8)

<https://youtu.be/qzYJC2AHbW8>

## Notes about CRTouch  
After checking it seems that the CR-Touch is not totally compatible with the HS mode, feed rate and the timings that this firmware (and most Marlin forks) uses for large mesh. If you have problems increase the value of the Z feed rate to 960 mm/min and/or disable the **HS mode** in the menu Advanced Settings/Probe Settings.  
  
![Probe Settings Menu](https://raw.githubusercontent.com/mriscoc/Ender3V2S1/refs/heads/Ender3V2S1-Bugfix/screenshots/probe-settings-2.jpg)