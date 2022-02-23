# Calibration

All Strix units come with per-unit calibration parameters written into their internal EEPROM memory. This document describes how user can perform their own calibration if a need should rise.

## Helper scripts

| Script | Usage | Description |
| --- | --- |  --- |
| read-comp-params.py | py read-comp-params.py COMx > params.json | Reads currently used compensation parameters from the unit. Use this to backup current parameters before attempting calibration! |
| write-params.py | py write-params.py COMx params.json | Writes compensation paramters from file to the units RAM, these are overwritten during boot from EEPROM. |
| write-params-eeprom.py | py write-params-eeprom.py COMx params.json | Writes compensation paramters from file to the units EEPROM, these are loaded to RAM during boot. Writing parameters to EEPROM does not load them to RAM so use write-params.py to do that. |
| manual-calibration-imeas.py | py manual-calibration-imeas.py COMx | Example script how to perform manual calibration of current measurements using a shunt resistor and external multimeter. |
| params-nocomp.json | - | File containing unity-gain parameters for clearing out all compensations. |

These scripts are located in the [calibration folder](https://github.com/Alshain-Oy/Strix/tree/main/calibration).

## Example: current measurement calibration
Script for manual current measurement calibration is provided in the git repository. It also serves as a template for more sophisticated calibration routines.

### Setup & measurement

A very simple shunt resistor method is used:

- Suitable shunt resistor with a known resistance is placed between *Vdrive+* and *Vdrive-*.
- DMM is connected parallel to the shunt resistor.
- Voltage is swept over the resistor, current is measured with the unit and voltage drop over the resistor with the DMM.
- Polynomial is fitted the measurements ( Strix supports up to 3rd order compensation polynomials ).
- Computed parameters are written to the units RAM.
- Same sweep is done again to verify that the compensation was correct.

This could be improved by either using a DMM with current measurement capabilities and placing it in series with the shunt resistor or by using a programmable current source and skipping the shunt resistor altogether.
