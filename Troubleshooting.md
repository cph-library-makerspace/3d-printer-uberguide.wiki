These 3D printers often have the same recurring issues. Listed are the trial-and-error solutions for these problems.

## Filament jam
If the filament appears jammed or clogged, you may need to partially or fully disassemble the print head to remove the clogged plastic.

Helpful videos:

https://www.youtube.com/watch?v=0goTwwAVb58

https://www.youtube.com/watch?v=6T993A2laSc&t=132s

## Poor bed adhesion
If the print is not properly adhering to the bed, raising the initial bed temperature to `5C` above the standard print temperature may help. Additionally, the Z offset may be lowered to increase the "squish" of the first layer, thereby increasing bed adhesion.

## Underextrusion
If the print is displaying evidence of underextrusion (not enough plastic is coming out, laying down plastic in an inconsistent string of beads) there are two likely culprits:
1. The z-offset is too low and is not allowing enough space for plastic to come out of the nozzle consistently.
2. The nozzle or extruder is clogged and must be removed and cleaned (see above YouTube videos). 
A cold pull where the nozzle is heated up to the melting point if the filament with a piece of filament in the extruder, then it is allowed to cool slightly below the print temperature before pulling the filament out, hopefully with burnt and clogged plastic in tow.

## Temperature fluctuations
If the bed or nozzle are failing to maintain a consistent temperature, run the `gcode` provided in this repository for either PLA or PETG depending on the main filament used in the problematic printer at the time of the issue. 
This `gcode` file will run a PID tune to calibrate the thermistor (temperature sensor).