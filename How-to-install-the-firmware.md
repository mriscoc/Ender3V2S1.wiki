## First steps
1. Check if your printer meets the firmware requirements here: https://github.com/mriscoc/Ender3V2S1/wiki#requirements
2. Choose the correct firmware version according to: https://github.com/mriscoc/Ender3V2S1/wiki#versions
3. Download the latest binary at the bottom of the **[release page](https://github.com/mriscoc/Ender3V2S1/releases/latest)**.
4. Shorter the firmware filename to something unique as: fw20221226.bin use a different filename each time.  

Consult a guide to update the firmware of your board, some have specific requirements, the SKR Mini for example,
requires the firmware name to be changed to "firmware.bin".

## Manual installation for Ender3 V2 and S1 with STM32F1 SoC  

1. Insert a blank and MBR, FAT32 and 4096 allocation unit formatted µSD in your PC/Mac
2. Copy the .bin file to the root of the card
3. Ensure that the name of the file was not previously used to update the printer.
   If necessary, rename the file.
4. Turn off the printer, disconnect any USB cable and insert the µSD card.
5. Turn on the printer, the upgrade firmware process will start automatically.
6. The display will be blank until the upgrade is finished (about 15 seconds).
7. If you are upgrading from the original firmware or other fork, please restore
   defaults.
8. Make the MPC/PID adjust and put the other [calibration parameters](https://github.com/mriscoc/Ender3V2S1/wiki/Calibration-Guides)

## Manual installation for Ender3 S1 with the STM32F4 SoC
If the printer ignores the .bin file at the root of the SD card then try the same as for the F1 version but:  
1. ... 
2. Copy the .bin file to a folder named STM32F4_UPDATE at the root of the card  
3. ...
> Note: Some F4s have problems with the CRTouch, currently the only solution is using the CRTouch to create a mesh as reference and edit it manually.

## Manual installation for Ender3 V2/S1 with the BTT SRK Mini E3 V3
Caution, the BTT SRK Mini E3 V3 board needs a [screen adapter](https://oshwlab.com/mackj12345/skr-mini-to-ender-3-v2-dwin-dispaly-adapter).  
For flash the firmare to this board you need to rename the firmware file to `firmware.bin` 

## Troubleshooting
Sometimes old configuration values stored in the EEPROM can produce unexpected
behaviors, if you have troubles go to the control menu and select `restore defaults`
and `store settings`. Also, some users reported that flashing the firmware again
or flashing an oficial Creality firmware version and then the updated firmware will
solve some issues, remember to change the name of the bin file between attempts.  

Try renaming the firmware file to a shorter filename like **F123.bin**.  

Updating the display firmware is **not mandatory** for this release.  

If you did change the DWIN_SET before and got a display as this:  
  
![Incompatible DWIN_SET](https://raw.githubusercontent.com/mriscoc/Ender3V2S1/Ender3V2S1-Released/display%20assets/Incompatible_DWIN_SET.jpg)

Then you need to update to a **compatible** display firmware and DWIN_SET assets. You will find the instructions to download and install the `display assets` from here: https://github.com/mriscoc/Ender3V2S1/tree/Ender3V2S1-Released/display%20assets

### If the screen doesn't work
If the screen doesn't work correctly, remains blank or the printer does not seem to boot,
connect the printer to a serial terminal (Termite, Pronterface, Octoprint, etc.) via USB
at 250,000 baud, check that you have the proper driver loaded. If the printer doesn't show
any messages and not responds to commands try with another SD card with a partition size
equal to or less than 16GB, format it to MBR, FAT32 and 4096 allocation unit and put in a
**renamed** .bin file to flash firmware again. If the printer seems to connect to the
terminal and responds to commands, your display unit could have an incompatible display
firmware loaded. Each firmware has its own iconset for the screen, also in the
Professional Firmware (PF) repository there are some updated display firmwares. Currently,
Marlin iconset and PF icon set are not interchangeable due to the extended support for
other UI in Marlin. Take note that the latest display firmware from Creality is also
incompatible with Marlin and PF. So, the general advice is, if the display is not working,
test the printer with a serial console to know that the printer is ok, if it is,
try the display firmware that the developer gives you for the specific display unit.
Make sure the screen is actually updating firmware. Please refer to the topic "[how to update the display](https://github.com/mriscoc/Ender3V2S1/wiki/How-to-update-the-display)" for more instructions.

## Remote install  
If you have Octoprint, install the plugin [Firmware Updater](https://plugins.octoprint.org/plugins/firmwareupdater/), with this plugin you be able to transfer and flash the firmware automatically. Check the [requisites](https://github.com/OctoPrint/OctoPrint-FirmwareUpdater/blob/master/doc/marlinbft.md) of the plugin.  
  
![](https://raw.githubusercontent.com/mriscoc/Ender3V2S1/screenshots/octoprint-firmware-update.jpg)

[![Watch the video](https://img.youtube.com/vi/Zv4aY6ALNLk/0.jpg)](https://youtu.be/Zv4aY6ALNLk)


<https://youtu.be/Zv4aY6ALNLk>
