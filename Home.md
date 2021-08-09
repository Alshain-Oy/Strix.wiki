# Strix SMU user guide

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

Strix uses a transimpendace amplifier to measure current so all measurements must be ground-referenced.

