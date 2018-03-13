# General
This status Indicator is a Win 10 IoT / Raspberry Pi based project to make certain states visible for others.

![Sample Setup (LED strip is from type APA102)](https://github.com/Gustice/Public-Status-Indicator/blob/master/Design/Image.jpg)

To run this project you need at least:
- a Raspberry pi with installed Windows 10 IoT
- a LED-Strip with LEDs of Type APA102 (connected to SPI0 Port)
- the LCD-Display is optional


It supports idle, waiting, successful and failed states and illustrates these states by displaying dynamic effects on a connected LED strip.

# Visualization
The different states behave different to emphasis the locked state.
![Visualization of IdleState](https://github.com/Gustice/Public-Status-Indicator/blob/master/Design/Screenshot_StateProcessing.jpg)

See this short video for a small impression: 
[All states](https://youtu.be/i1epTyycgEI)

See this video for the blaming profile:
[Blaming profile](https://youtu.be/fYog4V1q88w)


## Idle
In idle the LED show just a moderate static gray value. That’s it.

## InProcess
A Gaussian pulse pattern is moving around the circle

## Good
In this state all LED pulse moderately, followed by a pause.

## Unstable
In this state the LED is pulsed two times, one pulse is displayed in green the second one in yellow. This shows for example that not all issues are solved, but it's already useful.

## Bad
In this state all LED pulse three times, followed by a short pause.

## Blame
In this state a certain direction can be approached by an blazing eye.

# Controlling
The device can be controlled via RestAPI (Ethernet) if the display is not attached.

# Design
In our opinion the best design for the indicator is something like what is shown in the following picture.

![Design suggestion](https://github.com/Gustice/Public-Status-Indicator/blob/master/Design/CAD/Indicator%20Design.png)

CAD-Files are given in: [CAD-Files](https://github.com/Gustice/Public-Status-Indicator/tree/master/Design/CAD)