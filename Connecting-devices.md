# Introduction

The flight controller's assembled circuit already includes enough sensors to fly a vehicle safely. However, you may want to attach some more external sensors/devices to get better performance.

<hr>

# Pinouts

<i>Images will be added later</i>

<hr>

# Connecting devices

<h1>Power port</h1> The power port supports pixhawk-compatible analog power modules. These modules can usually sense 30-90a and upto 8-12s voltages which is more than enough. However, you will need to calibrate in the software after you connect them. Pixhawk-compatible units come with 6-Pos DF13 connectors which can be directly plugged into the board. the power from these modules serves as the primary power input for the flight controller. A custom Power-module can be created by referring to the above pinouts.

<h1>RC-IN</h1> The RC-IN ports supports SBUS/IBUS/CRSF Radios for the radio-signals. the port can be repurposed for other purposes, but it is recommended to use Serial-RX on this port as it is a hardware-serial port which is stable & reliable. Telemetry output or VTX control can be done on this port as well. 

<h1>GPS port</h1> The GPS port supports pixhawk-compatible GPS units (only serial ones). Any other GPS unit can be used but a custom harness will have to be made before it can be used. M10 or M9 U-blox GPSes are recommended but M8 and M7 U-blox GPSes will also work.

<h1>Soft serial port</h1> It is a software-serial bit-banged port. It can be used for non-critical purposes, like optical-flow or VTX control.

<h1>LED port</h1> you can connect any ws2812b led strip to this port, which can be controlled via the software. You <b>must</b> connect the power module if connecting LEDs here. If using power from SERVO/ESC rail, the LED VCC must be <b>externally</b> connected to the 5V and GND power rails to avoid damage to the flight controller as the LEDs <i>may</i> draw significant current.

