# Welcome to the best Ender 3 V2/S1 firmware
This firmware is based on [Marlin](https://github.com/MarlinFirmware/Marlin), has been optimized and has enhancements for the Creality Ender 3 V2/S1 and similar printers (Neo/Max/Plus). This is an **universal firmware** that can be used in both RET6 and RCT6 STM32X chips that have 256k or 512k Flash memory. The firmware and its wiki are not really intended for beginners but as a supplement to already existing guides.  

## How to search in this Wiki
Use the search box of Github to write your keywords and select `In this repository` then in the list of results select `Wikis`  
![image](https://user-images.githubusercontent.com/2745567/214766100-0451882e-f731-4e70-9cb3-813ab7aebe07.png)

## Main topics
 - [How to install the firmware](https://github.com/mriscoc/Ender3V2S1/wiki/How-to-install-the-firmware)
 - [Firmware features](https://github.com/mriscoc/Ender3V2S1/wiki/Firmware-features)  
 - [Getting started](https://github.com/mriscoc/Ender3V2S1/wiki/Calibration-Guides)
 - [Saving preferences in Configuration Files](https://github.com/mriscoc/Ender3V2S1/wiki/Configuration-files)
 - [Installing a BL/3D/CRTouch](https://github.com/mriscoc/Ender3V2S1/wiki/3D-BLTouch)
 - [Adaptive Mesh Leveling (AML)](https://github.com/mriscoc/Ender3V2S1/wiki/Adaptive-Mesh-Leveling-(AML))
 - [Connecting to a host like Octoprint/Pronterface](https://github.com/mriscoc/Ender3V2S1/wiki/Octoprint)
 - [How to make the Manual Mesh](https://github.com/mriscoc/Ender3V2S1/wiki/Manual-Mesh)  
 - [How to apply a color theme](https://github.com/mriscoc/Ender3V2S1/wiki/Color-Themes)  
 - [Third party videos](https://github.com/mriscoc/Ender3V2S1/wiki/Third-party-videos-and-articles-about-of-Professional-Firmware)  
  
   
<img align="left" src="https://raw.githubusercontent.com/mriscoc/Ender3V2S1/Ender3V2S1-Released/screenshots/main.jpg" width="270" height="480" />
<img  src="https://raw.githubusercontent.com/mriscoc/Ender3V2S1/Ender3V2S1-Released/screenshots/main-iconset.jpg" width="270" height="480" />

## Requirements
In order to use this firmware, your printer must meet the following requirements:
- A compatible control board: Creality 4.2.2, 4.2.3, 4.2.7, V24S1_301 with a STM32F103 or STM32F401 SoC; or SKR Mini E3 V3 for Ender series printers with a STM32G0 SoC.
- A DWIN, DACAI, TJC or SYNWIT color display with encoder knob. Touch or legacy monochrome screens are not totally supported, but there is a preliminary support for the CR10 type displays and some Marlin TFT touch screens.

*You can modify your printer to meet these requirements*. 

## Versions and binary name nomenclature
- **Ender 3v2 MM**: if you have the Ender 3v2 near to stock then use this version (Manual Mesh).
- **Ender 3v2 BLT**: use this version if you installed a CR/3D/BLTouch level sensor in the Ender 3v2.
- **Ender 3S1**: use this version if you have an Ender 3S1 printer with CRTouch, (F1 is for the STM32F103 and F4 is for the STM32F401 SoC)

You can download the __latest binaries__ from the assets at the bottom of
the __[release page](https://github.com/mriscoc/Ender3v2/releases/latest)__.
To know if you have the last release go to the info page in the display of
your printer and compare the release build date with the name of the binary
file. 

MM - Firmware for Manual Mesh, use it if you don't have a probe.  
BLT - BL/3D/CR Touch probe support.  
UBL - [Unified Bed Leveling](https://marlinfw.org/docs/features/unified_bed_leveling.html)  
T13 - [Marlin #13 temperature sensor](https://github.com/mriscoc/Special_Configurations/releases/tag/T13) (like Sprite Pro Extruder)  
IS - [Input Shaping](https://github.com/mriscoc/Ender3V2S1/wiki/Input-Shaping-(IS))  
LA - [Linear Advance](https://github.com/mriscoc/Ender3V2S1/wiki/Linear-Advance-(LA))  
MPC - [Model Predictive Temperature Control](https://github.com/mriscoc/Ender3V2S1/wiki/Model-Predictive-Temperature-Control-(MPC))  
CVLM - [CV Laser Module](https://github.com/mriscoc/Special_Configurations/releases/tag/CVLM)  
EZABL - support the "[EZABL Pro](https://github.com/mriscoc/Special_Configurations/releases/EZABL)" probe from TH3D Studio  
BQMPv2 - [Biqu microprove v2.](https://biqu.equipment/collections/leveling-system/products/microprobe-v1-0-for-b1-printers-h2-extruders-ender-3)  
  
The filename follows the convention:  
  
> Ender3V2-422-MM-**YYYYMMDD**.bin
  
Where YYYYMMDD indicates the date of the build. 422 refers to the mainboard
version **4.2.2**, 423 refers to the mainboard version **4.2.3**, and 427 is for the **4.2.7** mainboard version, if you got
a **4.3.1** board use the 422 version. SKRMINI version is currently for the
BTT SKR Mini E3 V3 board ([needs a screen adapter](https://github.com/mriscoc/Ender3V2S1/discussions/131#discussioncomment-5270003)).

For example, if you want a firmware for your Ender-3 V2 printer with a control
board version 4.2.2, CRTouch and support for UBL, you should download the file:

> Ender3V2-422-BLTUBL-YYYYMMDD.bin

![Identificando_version_de_placa](https://user-images.githubusercontent.com/2745567/168324748-0c6dca47-41f3-4ad5-9146-a1a3caf6a7ce.jpg)

### Special Firmware versions for TJC and CR10DSPLY
Some printers have a [TJC display](https://github.com/mriscoc/Ender3V2S1/issues/542) which requires special printer firmware due to the lack of some features of these displays. The official builds of printer firmware with special support for TJC displays have the letters **TJC** in the file name, for example: Ender3S1-F1-UBL-**TJC**-MPC-YYYYMMDD.bin.
For the former monochrome LCD display 12864 support there are printer firmware with the letters **CR10DSPLY** in the firmware file name.

### UBL versions
Binaries with UBL in their filename have support for [Marlin Unified Bed Leveling](https://marlinfw.org/docs/features/unified_bed_leveling.html), this system is similar to the bilinear leveling but with a few extra features to provide users with more control. There are multiple guides on the web about UBL, we recommend reading about it before using this new leveling system.

* https://marlinfw.org/docs/features/unified_bed_leveling.html
* https://all3dp.com/2/marlin-ubl-unified-bed-levelin-simply-explained/
* https://www.3dmakerengineering.com/blogs/3d-printing/unified-bed-leveling-marlin
* https://hackaday.com/2022/01/14/3d-printering-getting-started-with-universal-bed-leveling/

### Model Predictive Temperature Control ([MPC](https://marlinfw.org/docs/features/model_predictive_control.html))
In the latest releases [MPC](https://github.com/mriscoc/Special_Configurations/releases/tag/MPC) is being incorporated in all versions. MPC has proven to be a better algorithm for keeping the nozzle temperature stable, and is also very useful for high power heaters.

> [!NOTE]
Due to lack of program memory space in the STM32F401 SoC, not all the features are available for the
precompiled binaries of Ender 3S1 F4, for the F4 with UBL version more [standard feature had to be removed](https://github.com/mriscoc/Ender3V2S1/issues/502).

## Special versions
There are several special configurations here: https://github.com/mriscoc/Special_Configurations/releases

- [Linear Advance (LA) versions](https://github.com/mriscoc/Ender3V2S1/wiki/Linear-Advance-(LA))
- [Input Shaping (IS) versions](https://github.com/mriscoc/Ender3V2S1/wiki/Input-Shaping-(IS))
- [Marlin #5 temperature sensor (T5) V6/Volcano](https://github.com/mriscoc/Special_Configurations/releases/tag/T5)
- [Marlin #13 (3950) temperature sensor (T13) 300°C support (Sprite Extruder Pro)](https://github.com/mriscoc/Special_Configurations/releases/tag/T13)
- [CV Laser Module Support (CVLM)](https://github.com/mriscoc/Special_Configurations/releases/tag/CVLM)  

## Compiling your firmware flavor
We do not provide basic support on compiling the source code, please refer to the many places on the web for how to compile the Marlin firmware. Custom firmware can be build using the [Configurator](https://github.com/mriscoc/Special_Configurations) and following the guidelines in the [Special Configurations repository](https://github.com/mriscoc/Special_Configurations/blob/main/README.md#creating-your-own-custom-configuration):  

![](https://raw.githubusercontent.com/mriscoc/Special_Configurations/main/images/Configurator.png)

## Preliminary support for monochrome (CR10 type displays) and MarlinUI touch screens
This release includes support for additional displays units with the Marlin ULTIPANEL mode.
  
https://github.com/mriscoc/Ender3V2S1/assets/2745567/87cb0a24-0f60-4ee4-831d-7bdf3ad9e160
  
https://github.com/mriscoc/Ender3V2S1/assets/2745567/34114135-2f3a-49d9-a312-30341c09a7c5

## Community links
* [Telegram](https://t.me/ender3v2s1firmware)
* [Reddit](https://www.reddit.com/r/Ender3v2Firmware) 
* [Facebook](https://www.facebook.com/groups/professionalfirmware)
* [Youtube](https://www.youtube.com/@3dprinterfirmware)
* [Discord](https://discord.com/invite/rVpqAp3Hha)

## Donations
Thank you for your support, I receive donations through [Patreon](https://www.patreon.com/mriscoc) and [Paypal](https://www.paypal.com/paypalme/mriscoc)   

[<img src="https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif">](https://www.paypal.com/donate?business=85SPAAR6UZEE8&currency_code=USD)

https://user-images.githubusercontent.com/2745567/143180943-f69f5967-34c1-421f-86a1-466ecccab97d.mp4
