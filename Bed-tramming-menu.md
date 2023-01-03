Bed tramming menu, allows to level the corners to get nozzle (X) and bed (Y) have parallels movements to each other.  

![](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/screenshots/Manual-leveling.jpg)  

In the Manual mesh version, the nozzle moves over each corner position and then goes down to z=0, you can use a piece of paper to adjust the knobs.

In the BLTouch version the corners leveling is semi-assisted, the printer does a z-home and moves the BLTouch over the leveling point then does a metering taking the relative distance between the corner and Z=0, the result of this relative height is showed in the display. You can adjust the leveling knobs until the values are similar in the four corners, they don't need to be zero because when the bed is warped (most of them are concave, see Fig 1), the corners are always higher than the center z=0 that is taken as reference. A slight difference between the corner heights of about 0,05 mm is enough.

Fig 1. Warped bed as seen with the Octoprint plugin Bed visualizer.  
<img src="https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/screenshots/Bed-visualizer.png" width="300" />

## Tramming Wizard:
If your printer has a BLTouch, now there is new way to do the leveling bed corners, you will find the bed tramming wizard, it can help you with the tramming procedure. The hardcoded tolerance for the difference between the highest corner and the lowest corner is 0.05 mm  

<img align="left" src="https://user-images.githubusercontent.com/2745567/182062178-ff1902b5-5f6e-4aa1-ba43-d4dd3b8d98e4.jpg">

![279850689_3081613732168674_622025523347939854_n](https://user-images.githubusercontent.com/2745567/182062198-37848324-42c6-4375-a66a-ce0f5cea6f5f.jpg)

#### Note1:
If your BLTouch doesn't go to some points, you have unreachable points because your probe/home offsets and/or physical dimensions, try to increase the probe margin in the probe settings menu.
For example, the points on the right are reachable positions if:

> Max X position (248) + Probe X Offset (-42) **>** Bed X size (230) - Probe Margin (30)  

If you continue to have a problematic test, disable the HS mode or decrease the probe z-feed rate, and review your BLTouch wire connections.
If nothing helps then your BLTouch could be incompatible with this firmware or the standard connectivity, some users have success re-routing the sensor wires to the z-end stop connector and recompiling the firmware for that connection.

#### Note2:
It is not necessary that the probe or nozzle goes exactly over the knob screws, that only has sense during the Assisted Tramming (G35), in more accuracy printers, where the screw thread type is known and you have the possibility to follow the indications for turn the leveling screws in degrees and minutes.
