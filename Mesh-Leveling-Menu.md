The `Activate leveling` item is only a tool, it is like typing M420 S1 for activate and M420 S0 to deactivate mesh leveling in a terminal. Mesh leveling is also deactivated by homing, that's why it is important to write `M420 S1` (or `G29 A` for UBL) after G28 in the start G-code script of your slicer.
  
**Important**: to enable the leveling system, a valid mesh must be loaded into memory. Verify if you have a valid mesh in memory by opening the mesh viewer.

![Mesh leveling menu](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/screenshots/mesh-leveling-1.jpg)
![Mesh leveling menu](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/screenshots/mesh-leveling-2.jpg)
![Mesh leveling menu](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/screenshots/mesh-leveling-3.jpg)
