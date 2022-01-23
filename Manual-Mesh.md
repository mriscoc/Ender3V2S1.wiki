## How to make the Manual Mesh

In latest version it is possible to launch the manual mesh from the screen, it
automatically preheats the bed and allows you precisely adjust Z and go to the
next point. Do not forget to save the mesh at the end.

### Enable Mesh level compensation  

Put in the **start Gcode script** of the slicer (Cura, Simplify, Prusaslicer,
Superslicer, etc.) after the `G28` the commands:  
```
G28 ; Home all axes
M420 S1 Z2 ; Use mesh level upto 2 mm
```

>  **Note**: if you have your printer connected to Octoprint, and you try to
print a g-code with the `M420` without a valid mesh you can get an `M112` error.
Please follow [this guide](https://github.com/mriscoc/Marlin_Ender3v2/wiki/Octoprint#error-handling)
to change the error handing in Octoprint.   

If the mesh level compensation is enabled while printing you can see the
color change in the z-offset icon:   
![](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/screenshots/mesh-leveling-status.jpg)   



[![Watch the video](https://img.youtube.com/vi/vcxM7-VK44k/maxresdefault.jpg)](https://youtu.be/vcxM7-VK44k)
<https://youtu.be/vcxM7-VK44k>
