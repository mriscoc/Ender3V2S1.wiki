## High speed serial communication
This firmware has a highspeed serial connection, please change the **Baudrate**
to AUTO or 250000 bps in host software such as Octoprint, Pronterface, etc. This firmware is **incompatible**
with the plugin *Meatpack* and it is unnecessary due to the higher communication speed.

> For BTT SKR boards the default baud is 115200.

![](https://raw.githubusercontent.com/mriscoc/Ender3V2S1/refs/heads/Ender3V2S1-Bugfix/screenshots/octoprint-serialconnection.png)

## Display print progress
Before you can view the print screen in Octoprint prints, you must configure the  [Octoprint G-code scripts](https://github.com/mriscoc/Ender3V2S1/wiki/Octoprint#octoprint-gcode-scripts).
Octoprint users can install: <https://plugins.octoprint.org/plugins/m73progress/>
for update the progress bar and Print time when print from host or if you slice
with Cura, you can use the Cura plugin **Display Progress on LCD** and select M73
as the time reporting method:

![](https://raw.githubusercontent.com/mriscoc/Ender3V2S1/Ender3V2S1-Released/screenshots/Cura_Display-Progress.jpg)

The status line shows the last message received through the Marlin core or by the
**M117** command.
It is recommended to install a plugin in your slicer or Octoprint
([Detailed Progress](https://plugins.octoprint.org/plugins/detailedprogress/),
[DisplayLayerProgress](https://plugins.octoprint.org/plugins/DisplayLayerProgress/))
to embed M117 commands to see, for example, the layer and Z height.

## Important ##
Raspberry Pi and many other hosts (PC) energize the USB port through the +V pin, it
can be dangerous for your host or for the printer connect a USB cable directly, also,
that could cause interferences, produce some glitches in the screen and communication,
see here <https://community.octoprint.org/t/put-tape-on-the-5v-pin-why-and-how/13574>.
It is important that you disable the +V pins as indicated in the next picture.

![USB +V disabling](https://raw.githubusercontent.com/mriscoc/Ender3V2S1/refs/heads/Ender3V2S1-Bugfix/screenshots/USB-disable-V.png)

## Octoprint gcode scripts
For propper use of this firmware and [Octoprint](https://docs.octoprint.org/en/master/features/gcode_scripts.html), use these G-code scripts
to configure your Octoprint installation.

![Octoprint-settings](https://github.com/mriscoc/Ender3V2S1/raw/Ender3V2S1-Released/screenshots/Octoprint-settings.jpg)

Before print job starts
```gcode
M75 {{ event.name }}
```
After print job completes
```gcode
M77 ; End print screen
;disable motors
M84
;disable all heaters
{% snippet 'disable_hotends' %}
{% snippet 'disable_bed' %}
;disable fan
M106 S0
```
After print job is cancelled
```gcode
M77 ; Stop print timer
M117 Cancelling
G27 ; Goto park position
M84 ; disable motors

;disable all heaters
{% snippet 'disable_hotends' %}
{% snippet 'disable_bed' %}

M106 S0 ; disable fan
M117 Print was cancelled
```
After print job is paused
```gcode
M76 ; Pause print screen
M117 Print was paused
```
Before print job is resumed
```gcode
M75 {{ event.name }}
M117 Print was resumed
```
After connection to printer is established
```gcode
M117 Octoprint is connected
```
Before connection to printer is closed
```gcode
M117 Octoprint was disconnected
```
## Protocol fine tuning
For proper indicate to printer that a job was cancelled from the Octoprint console
the G-code M524 must be sent instead of M25 (Pause). Go to `Octoprint Settings` / `Printer` /
`Serial Connection` / `Firmware & protocol` and scroll down to `Protocol fine tuning`.
Then change SD Cancel Command to [`M524`](https://marlinfw.org/docs/gcode/M524.html),
also remove the `M25`from the pausing commands.

![image](https://github.com/user-attachments/assets/40846ea7-78c2-47fa-82f5-2912dc44815a)

Also add the `M524` to Emergency commands and long running commands.

## Error Handling
Octoprint can sometimes send an emergency stop (kill) signal to the printer if it gets an unexpected response, for example when you try to enable the [leveling system without a valid mesh loaded in memory](https://github.com/mriscoc/Ender3V2S1/wiki/Mesh-Leveling-Menu). If you get an **M112** interrupt error on your printer and want to ignore this warning, change the error handling settings in Octoprint:
![](https://raw.githubusercontent.com/mriscoc/Ender3V2S1/refs/heads/Ender3V2S1-Bugfix/screenshots/octoprint-error-handling.png)

## Arc Welder
Active the option "G90/G91 overrides relative extruder mode" in Octoprint Settings/Features if use
the [Arc Welder](https://github.com/FormerLurker/ArcWelderPlugin#printer-settings)
plugin.
![](https://raw.githubusercontent.com/mriscoc/Ender3V2S1/refs/heads/Ender3V2S1-Bugfix/screenshots/G90-G91.jpg)

## Bed level visualizer support
You can use the plugin
[Bed Level Visualizer](https://plugins.octoprint.org/plugins/bedlevelvisualizer/)
to get an image and the data of the mesh leveling for manual mesh or bltouch.

<img src="https://raw.githubusercontent.com/mriscoc/Ender3V2S1/refs/heads/Ender3V2S1-Bugfix/screenshots/Bed-visualizer.png" width="500"/>

#### To obtain just the mesh data use this code in the configuration page of the plugin:
```gcode
M155 S30  ; set temperature reporting delay, use a value longer than the time it takes for your leveling command to complete.
@BEDLEVELVISUALIZER  ; instruct plugin to start recording responses from printer.
M420 V    ; Get bed leveling mesh data.
M155 S3   ; set the temperature reporting delay back to a shorter time span.
```
#### To take a new mesh in non UBL versions, use this code in the configuration page of the plugin:
```gcode
M155 S30  ; set temperature reporting delay, use a value longer than the time it takes for your leveling command to complete.
G28 XYO   ; Do an optional XY home
G28 Z     ; Do a Z home
@BEDLEVELVISUALIZER  ; instruct plugin to start recording responses from printer.
G29       ; Take a ABL bed leveling mesh.
M155 S3   ; set the temperature reporting delay back to a shorter time span.
```
If this g-code script is not working for you, try increasing the value for the `processing time` in the Bed Level Visualizer **plugin settings**.

#### To take a new mesh in UBL versions, use this code in the configuration page of the plugin:
```gcode
M155 S30  ; set temperature reporting delay, use a value longer than the time it takes for your leveling command to complete.
G29 P1    ; Take a bed leveling mesh.
@BEDLEVELVISUALIZER  ; instruct plugin to start recording responses from printer.
M420 V    ; Get bed leveling mesh data.
M155 S3   ; set the temperature reporting delay back to a shorter time span.
```

## EEPROM editor
This firmware is compatible with the Octoprint plugin
[Marlin EEPROM Editor](https://plugins.octoprint.org/plugins/eeprom_marlin/)
![](https://plugins.octoprint.org/assets/img/plugins/eeprom_marlin/config.png)
![](https://plugins.octoprint.org/assets/img/plugins/eeprom_marlin/backup.png)

## Remote firmware update
Install the plugin [Firmware Updater](https://plugins.octoprint.org/plugins/firmwareupdater/), with this plugin you be able to transfer and flash the firmware automatically.

![](https://raw.githubusercontent.com/mriscoc/Ender3V2S1/refs/heads/Ender3V2S1-Bugfix/screenshots/octoprint-firmware-update.jpg)

**For Ender 3v2**
![](https://raw.githubusercontent.com/mriscoc/Ender3V2S1/refs/heads/Ender3V2S1-Bugfix/screenshots/octoprint-firmware-update-3.jpg)

**Select file and press "Flash from file"**
![](https://raw.githubusercontent.com/mriscoc/Ender3V2S1/refs/heads/Ender3V2S1-Bugfix/screenshots/octoprint-firmware-update-2.jpg)

[![Watch the video](https://img.youtube.com/vi/Zv4aY6ALNLk/0.jpg)](https://youtu.be/Zv4aY6ALNLk)
<https://youtu.be/Zv4aY6ALNLk>
