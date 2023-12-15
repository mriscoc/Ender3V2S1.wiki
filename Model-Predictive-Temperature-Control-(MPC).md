Currently, most of the precompiled binaries of the Professional Firmware are using MPC instead of PID for the extruder temperature control.

It is possible to enable this special feature by editing the configuration file. This Marlin feature will allow for more precise control of the temperature of the hotend and a very low overshoot. Currently it is being incorporated in all firmware versions for devices with enough program memory.

![MPC](https://user-images.githubusercontent.com/2745567/185025115-3ba92553-6c9e-4f6d-8154-765e72849910.png)

From the [Marlin documentation](https://marlinfw.org/docs/features/model_predictive_control.html):

"Temperature is commonly controlled with a PID algorithm. The basic premise of PID is that the further the temperature is from the set-point, the more power is applied. If you could supply PID with perfect temperature information, it could, in principle, apply perfect control. However real-life temperature information comes from sensors which exhibit both latency and noise. Model predictive control takes a different approach to PID. Instead of trying to control against the sensor output, it maintains a simulation of the system and uses the simulated hotend temperature to plan an optimal power output. The simulation has no noise and no latency, making near perfect control possible. To prevent the simulated system state diverging from the real life hotend state, the simulated temperature is continually gently dragged towards the temperature measure from the sensor. This does introduce a little noise and latency into the simulated system but the effect is far smaller than for PID."

This firmware supports MPC trought a MPC settings menu:

<img align=left src="https://user-images.githubusercontent.com/2745567/185025312-f5f30aa5-e6f2-499a-96c7-be7a5ee64c00.jpg"></img>![MPC2](https://user-images.githubusercontent.com/2745567/185025331-62fde76a-7fd4-4807-b64a-65a043a2f4f2.jpg)

To compile firmware with MPC, enable `MPCTEMP` and disable `PIDTEMP` in **configuration.adv** file, or enable MPC in the Professional Firmware Configurator, set the proper heater power and run MPC Autotune.

This feature was implemented in Marlin core by the user @tombrazier.

## Donations
Thank you for your support, I receive donations through [Patreon](https://www.patreon.com/mriscoc) and [Paypal](https://www.paypal.com/paypalme/mriscoc)   

[<img src="https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif">](https://www.paypal.com/donate?business=85SPAAR6UZEE8&currency_code=USD)

