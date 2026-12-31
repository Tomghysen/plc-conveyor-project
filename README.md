# PLC Shuttling Conveyor

A conveyor that runs back and forth between two limit switches, controlled by a PLC panel I designed, wired and programmed at home.

<p align="center">
  <img src="photos/conveyor_running.gif" alt="Conveyor running">
</p>

<p align="center">
  <img src="photos/panel_front.jpg" height="420" alt="Panel front">
  <img src="photos/panel_inside.jpg" height="420" alt="Panel inside">
</p>

## What it does

- **Auto:** press start and the belt shuttles, reversing at each limit switch
- **Manual:** jog left or right
- **Speed:** set by a pot on the door
- **E-stop:** a safety controller drops out the drive's supply, and it won't restart until it's released, reset and started again
- **HMI:** Bulbasaur starts, Charmander stops, Pikachu and Squirtle jog

## Program

The ladder is split into setup, read, decide and write sections. This is the core of the decide section: one latch for auto running, one for direction.

![Auto running and direction latches in ladder logic](program/auto_and_direction_latches.png)

[Full PLC and safety program (PDF)](program/plc_and_safety_program.pdf)

## Electrical drawings

Five pages, drawn in QElectroTech, with wire numbers that match the panel. This is the power page.

![Power drawing showing supply, contactor, drive, motor and 24 VDC supply](drawings/power.png)

[Full electrical drawings (PDF)](drawings/electrical_drawings.pdf)

## Drive output

Measured phase to phase at the motor terminals. Blue is the drive's PWM voltage, about 700 V peak to peak. Yellow is the motor current, which the windings smooth into a sine wave.

<p align="center">
  <img src="photos/scope.jpg" width="600" alt="Oscilloscope showing PWM voltage and motor current">
</p>

## Hardware

| | |
|---|---|
| PLC | Omron CP1H with MAD44 analog module |
| Safety | Omron G9SP safety controller, contactor with feedback monitoring |
| Drive | ABB ACS150, 0.18 kW motor |
| HMI | RS PRO touchscreen, RS-232 |

## See more

- **Videos:** [auto run](videos/auto_run.mp4) · [e-stop and reset](videos/estop_and_reset.mp4) · [HMI control](videos/hmi_control.mp4) · [speed control](videos/speed_control.mp4)
- [All photos](photos)
