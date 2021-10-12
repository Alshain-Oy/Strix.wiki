# Strix SMU user guide

## Specs

- Max voltage range: -20 V .. 20 V
- Max current range: -10 mA .. 10 mA
- Voltage ranges:
  - &#177;20 V
  - &#177;2.5 V
  - &#177;0.3 V
- Current ranges:
  - &#177;10 mA
  - &#177;100 µA
  - &#177;1 µA
  - &#177;100 nA
- DC accuracy: <0.1% ( calibrated against Keysight 34461A )
  - Mean drive voltage error: 15 ppm
  - Mean voltage measurement error: 5 ppm
  - Mean drive current error: 150 ppm
  - Mean current measurement error: 50 ppm
- Integrated temperature stabilization to reduce drifts and gain errors
- Noise equivalent number of digits: 5 digits ( 200ms integration time )

## Installation

**Software requirements:**

- Python 3.x
  - Requires Pyserial library
- FTDI VCP Driver




## Front panel

[[/images/connector-diagram.png|Connector diagram]]

**Connectors:**

- *Drive+* Positive drive terminal
- *Guard* Guard voltage output, follows either _Drive+_ or _Sense+_
- *Sense+* Positive terminal for 4-wire operation
- *Sense-* Negative terminal for 4-wire operation
- *Drive-* Negative drive terminal, all current flowing out from _Drive+_ must go into this terminal
- *Ext* Additional voltage input ( range: -1V .. 1V )

All SMA connector shields are connected to the system ground.


## Operating principles

[[/images/current-flow.png|Current flow]]

Strix uses a transimpendace amplifier to measure current so DUT must be floating.

