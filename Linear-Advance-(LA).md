In order to use linear advance with the Professional firmware you must to install a pre-build binary with LA enabled such as the ones provide at: https://github.com/mriscoc/Special_Configurations/releases/tag/LinearAdvance or compile a custom build with the **LA** feature activated in the Configurator.  
  
Linear advance (LA) is a feature that improves the quality and speed of 3D printing by adjusting the extrusion rate according to the print speed and material viscosity. It helps to reduce over-extrusion at the end of each move and under-extrusion at the start of each move, resulting in sharper corners and smoother surfaces. Linear advance also allows for higher printing speeds without compromising print quality, as long as the extruder can handle the rapid speed changes.

To use LA, you need to enable it in your printer’s firmware and calibrate it for your specific filament type and temperature. You also need to activate it in your slicing software by adding a G-code command that sets the linear advance factor (K) for your filament. The K factor is a measure of how much the filament compresses or expands when extruded at different speeds. A higher K factor means more compression or expansion, and a lower K factor means less. The optimal K factor depends on various factors, such as the nozzle size, layer height, print speed, and filament material.

You can find more information about linear advance and how to set it up in your printer and slicer in these web pages:

- [How to Set Up Linear Advance in Marlin | All3DP](https://all3dp.com/2/linear-advance-cura-marlin/)
- [Linear Advance | Marlin Firmware](https://marlinfw.org/docs/features/lin_advance.html)
- [What is “Linear Advance” and its effect on your 3D printing process.](https://simarmannsingh.wordpress.com/2019/12/26/what-is-linear-advance-and-its-effect-on-your-3d-printing-process/)
- [What Is Linear Advance 3D Printing - Art Candidate](https://artcandidate.com/what-is-linear-advance-3d-printing)
- [Linear Advance in Prusa3D](https://help.prusa3d.com/article/linear-advance_2252)

This feature works even for stepper drivers in standalone mode (Creality 4.2.2, 4.2.7, F1, F4), there was an old problem with the configurations of the drivers that Creality uses on its boards, but some time ago, that was resolved by this: https://github.com/MarlinFirmware/Marlin/pull/24533. The precompiled binaries for LA have Classic Jerk and S-Curve Acceleration disabled and Junction Deviation enabled.

## [Marlin Linear Advance Documentation](https://marlinfw.org/docs/features/lin_advance.html)
Under default conditions, extruder axis movement is treated in the same way as the XYZ linear axes. The extruder motor moves in linear proportion to all the other motors, maintaining exactly the same acceleration profile and start/stop points. But an extruder is not a linear system, so this approach leads, most obviously, to extra material being extruded at the end of each linear movement.

Take the common test-cube as an example. Even with the best tuning the corners are usually not sharp, but bleed out. The top solid infill displays roughness where the print direction changes on perimeters. These problems are minor or even imperceptible at low printing speeds, but they become more noticeable and problematic as print speeds increase.

Tuning the flow can help, but this may lead to under-extrusion when starting new lines. Some slicers include an option to end extrusion early in each move, but this adds more complexity to the G-code and has to be re-tuned for different temperatures and materials.

Since the root cause is pressure, LIN_ADVANCE de-couples extrusion from the other axes to produce the correct pressure inside the nozzle, adapting to the printing speed. Once Linear Advance is properly tuned, bleeding edges and rough solid infill should be nearly eliminated.

![LA Test](https://user-images.githubusercontent.com/2745567/185054698-ce72b18b-66dd-4534-8e3a-e9c6684071f6.png)
From [Prusa site](https://help.prusa3d.com/article/linear-advance_2252). Calibration G-code printed with PLA at 215 °C. Most consistent line achieved with K-value 0.05 (green square).

### Advantages

- Better dimensional precision due to reduced bleeding edges.
- Higher printing speeds are possible without any loss of print quality - as long as your extruder can handle the needed speed changes.
- Visible and tangible print quality is increased even at lower printing speeds.
- No need for high acceleration and jerk values to get sharp edges.

### Important

- Some slicers have options to control the nozzle pressure. Common names are: Pressure advance, Coast at end, extra restart length after retract. Disable these options as they will interfere with Linear Advance.
- Also disable options like wipe while retract or combing. There should be almost no ooze, once the proper K-Factor is found.
- Recheck retraction distance, once Linear Advance is calibrated and working well. It may even be as low as 0, since pressure control reduces the material pressure at the end of a line to nearly zero.
- Don't forget to do the [**Calibration**](https://marlinfw.org/docs/features/lin_advance.html#calibration)

### Evaluating the Calibration Pattern
The transition between Slow Printing Speed phases and Fast Printing Speed phases are the points of interest to determine the best matching K-Factor. Following illustration shows a magnified view of a line where the K-Factor is too low:

![LA](https://marlinfw.org/assets/images/features/lin_advance/k-factor_low.png)


## Donations
Thank you for your support, I receive donations through [Patreon](https://www.patreon.com/mriscoc) and [Paypal](https://www.paypal.com/paypalme/mriscoc)   

[<img src="https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif">](https://www.paypal.com/donate?business=85SPAAR6UZEE8&currency_code=USD)