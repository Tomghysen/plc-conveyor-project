# PLC Shuttling Conveyor

A conveyor that runs back and forth between two limit switches, controlled by a PLC panel I designed, wired and programmed at home.

![Conveyor running](photos/conveyor_running.gif)

<p>
  <img src="photos/panel_front.jpg" height="420" alt="Panel front">
  <img src="photos/panel_inside.jpg" height="420" alt="Panel inside">
  <img src="photos/full_rig.jpg" height="420" alt="Panel and conveyor">
</p>

## What it does

- **Auto:** press start and the belt shuttles, reversing at each limit switch
- **Manual:** jog left or right
- **Speed:** set by a pot on the door
- **E-stop:** a safety controller drops out the drive's supply, and it won't restart until it's released, reset and started again
- **HMI:** Bulbasaur starts, Charmander stops, Pikachu and Squirtle jog

## Hardware

| | |
|---|---|
| PLC | Omron CP1H with MAD44 analog module |
| Safety | Omron G9SP safety controller, contactor with feedback monitoring |
| Drive | ABB ACS150, 0.18 kW motor |
| HMI | RS PRO touchscreen, RS-232 |

## See more

- **Videos:** [auto run](videos/auto_run.mp4) · [e-stop and reset](videos/estop_and_reset.mp4) · [HMI control](videos/hmi_control.mp4) · [speed control](videos/speed_control.mp4)
- [Electrical drawings](drawings/electrical_drawings.pdf)
- [PLC and safety program](program/plc_and_safety_program.pdf)
- [All photos](photos)

## Drive output

Measured at the motor terminals. Blue is the drive's PWM voltage, about 700 V peak to peak. Yellow is the motor current, which the windings smooth into a sine wave.

<img src="photos/scope.jpg" width="600" alt="Oscilloscope showing PWM voltage and motor current">
