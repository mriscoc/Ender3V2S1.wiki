Many calibrations, bed tramming, z-offset, mesh leveling could be affected by temperature, more on some printers than others. If your printer does not have hardware modifications (stock) you can use the firmware as it is. If you made any hardware changes (bed, hot-end, fan duct, etc.) you must adjust some physical parameters.

## Basic calibrations
1. Preheat your printer (`Prepare / Preheat`) and wait for thermal stabilization.
2. Do Bed Tramming ([`Prepare / Bed Tramming`](https://github.com/mriscoc/Ender3V2S1/wiki/Bed-tramming-menu))
3. If you have a probe set your Z-offset (`Prepare / Z probe wizard`)
4. Build a mesh leveling (`Prepare` / [`Build mesh`](https://github.com/mriscoc/Ender3V2S1/wiki/Manual-Mesh) - [`Auto level`](https://github.com/mriscoc/Ender3V2S1/wiki/3D-BLTouch))

## Extended calibrations
1. Physical settings (Min/Max X/Y/Z Positions and Bed size) (`Advanced / Physical settings`)
2. Hotend and bed PID (`Advanced / Hotend-Bed PID`)
3. Steps calibration (`Control / Motion / Steps`)

## Software configurations
1. [Slicer start/stop G-code scripts.](https://github.com/mriscoc/Ender3V2S1/wiki/Slicer-G-code-Scripts)
2. Slicer post processing scripts.
3. [Octoprint G-code scripts.](https://github.com/mriscoc/Ender3V2S1/wiki/Octoprint)

There are several sources for information about of how to do these calibrations on the web and YouTube.

* https://teachingtechyt.github.io/calibration.html#esteps  
* https://youtu.be/xzQjtWhg9VE  
