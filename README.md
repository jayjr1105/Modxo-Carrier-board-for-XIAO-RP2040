Modxo carrier board for use with the XIAO RP2040 board
<img width="1628" height="1114" alt="2026-12-15_10-48" src="https://github.com/user-attachments/assets/b87339a9-a340-49a4-a13d-4ce6ad2522d3" />
<img width="1629" height="1111" alt="2026-12-15_10-49" src="https://github.com/user-attachments/assets/638c26db-27b7-4ec3-a210-534bba22451b" />


Follow original Modxo notes for flashing firmware but the file you want should go something like this "XIAO-RP2040 Prometheos V1.x.x.uf2"
https://github.com/Team-Resurgent/Modxo

Assembly and installation:
Assembly was meant to be simple and straight forward.  I removed all components that were unnecessary for booting a custom BIOS or pre-boot environment.  This is bare bones what you need to get PrometheOS running.
Entire parts list is as follows
1. This Carrier PCB
2. 0603 100 ohm Resistor Network (4 resistors in the package)
3. SOD-323 silicone diode (1N4148WS most common)
4. RP2040 from XIAO (Seeed Studio)
5. 2x6 female pin header

Submit Gerber file (zip) to your favorite PCB fab with following settings (I use JLC)
-2 Layer
-1.2 or 1.6mm thickness
-FR4 Material
-HASL or OSP surface finish
-1 oz copper
-Tented VIA

**Changing or upgrading any of those settings may raise the PCB cost significantly

Pictures placeholder
