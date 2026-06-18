## STM32DIP20 breakout

A minimal 20-pin DIP footprint STM32 breakout board, designed for easy prototyping of
breadboard or stripboard projects. 

It breaks out the compact 3x3mm UFQFPN20 footprint to a 20-pin 0.1" spacing
with minimal support components. 

It additionally does break out the SWD pins to a 3-pin header for ease of programming, much like the Raspberry Pi Pico

Note that no voltage regulator is included, so the supported voltage range is 1.65V to 3.6V.

### Compatible hardware: 

This board is designed to be compatible with the STM32L011F3U6, STM32L011F4U6, STM32C011F4U6, and STM32C011F6U6.

| STM32 Chip    | RAM | Flash | Notes                |
|---------------|-----|-------|----------------------|
| STM32L011F3Ux | 2kB | 8kB   | First batch produced |
| STM32L011F4Ux | 2kB | 16kB  |                      |
| STM32C011F4Ux | 6kB | 16kB  |                      |
| STM32C011F6Ux | 6kB | 32kB  |                      |

With some modifications (largely just removed passives and adjusted pinout on the support board) due to the different pinout, it should also be compatible with the STM8S003F3U 8 bit chips

### Pinout:
The pin layout is a [one-to-one match](docs/pinoutDiagram.png) to the original UFQFPN20 layout, aside from the addition of the SWD pins.
<img src="docs/pinoutDiagram2.png" width=80%>

### Schematic:

<img src="docs/STM32DIPSchematic.svg" width=80%>
