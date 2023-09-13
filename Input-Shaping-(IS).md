Input shaping (IS) is a feature that reduces the ringing artifacts caused by the vibrations of the printer’s moving parts. Ringing is the wavy pattern that appears on the edges of printed objects, especially when printing at high speeds or with high acceleration. IS works by applying a filter to the movement commands sent to the stepper motors, so that they avoid exciting the natural frequencies of the printer’s frame and belts. This results in smoother and cleaner prints, as well as faster printing times.

![image](https://user-images.githubusercontent.com/2745567/209098395-4c68f7ae-6869-4d1c-8aa8-9d4ca2839cd0.png)

From **Wikipedia**:
In control theory, input shaping is an open-loop control technique for reducing vibrations in computer-controlled machines. The method works by creating a command signal that cancels its own vibration. That is, a vibration excited by previous parts of the command signal is cancelled by vibration excited by latter parts of the command. IS is implemented by convolving a sequence of impulses, known as an input shaper, with any arbitrary command. The shaped command that results from the convolution is then used to drive the system. If the impulses in the shaper are chosen correctly, then the shaped command will excite less residual vibration than the unshaped command. The amplitudes and time locations of the impulses are obtained from the system's natural frequencies and damping ratios. Shaping can be made very robust to errors in the system parameters.

To use IS in Marlin, you need to enable it in your printer’s firmware and calibrate it for your specific printer model and configuration. You also need to activate it in your slicing software by adding a G-code command that sets the IS mode and parameters for your print. The IS mode determines the type of filter used, such as ZV (Zero Vibration), ZVD (Zero Vibration Derivative), EI (Einsy Isolation), or MZV (Minimum Zero Vibration). The IS parameters are the resonance frequencies of your printer’s X and Y axes, which can be measured using an accelerometer or a test print.

Currently Marlin is experimenting with IS (IS) support. You can follow the progress of that feature here: https://github.com/MarlinFirmware/Marlin/pull/24797 

From that post:
> Use record and replay of Bresenham algorithm calculations to effect ZV IS for X and Y axes.
It's quite rough and ready at present. At least the following are on my mind:
It requires record buffers which consume more SRAM than I like. Longer term there are ways of doing this with no buffers. The "echo" comes after the main signal.

There are mixed reports about if it is working with stock Creality boards, its parameters will be set using a menu in Control/Motion or using the M593 G-code.


## Donations
Thank you for your support, I receive donations through [Patreon](https://www.patreon.com/mriscoc) and [Paypal](https://www.paypal.com/paypalme/mriscoc)   

[<img src="https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif">](https://www.paypal.com/donate?business=85SPAAR6UZEE8&currency_code=USD)