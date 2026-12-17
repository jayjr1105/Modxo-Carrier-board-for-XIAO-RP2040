Modxo carrier board for use with the [Seeed XIAO RP2040](https://www.seeedstudio.com/XIAO-RP2040-v1-0-p-5026.html) board (avoid the RP2040 plus and RP2350 boards as they are untested)

<img width="1092" height="747" alt="2026-12-16_21-03" src="https://github.com/user-attachments/assets/d09df099-29b5-4a8d-a9d8-c48c45613f84" />
<img width="1093" height="751" alt="2026-12-17_08-48" src="https://github.com/user-attachments/assets/e04a8e1d-07ee-4ef1-9d00-64e23392c5ee" />
<img width="1094" height="749" alt="2026-12-16_21-04" src="https://github.com/user-attachments/assets/bb2f234a-0a8a-492b-89e7-d5cc996daf8d" />


Follow original Modxo notes for flashing firmware but the file you want should go something like this "XIAO-RP2040 Prometheos V1.x.x.uf2" (download from [Pandora](https://github.com/Team-Resurgent/Pandora) or [here](https://digiex.net/threads/prometheos-1-6-0-download-open-source-modchip-os-for-the-original-xbox.19144/))

<img width="682" height="460" alt="2026-12-17_09-05" src="https://github.com/user-attachments/assets/4d8d748c-fa3a-4b89-8f70-7eddb5eb469a" />

https://github.com/Team-Resurgent/Modxo

Assembly and installation:
Assembly was meant to be simple and straight forward.  I removed all components that were unnecessary for booting a custom BIOS or pre-boot environment.  This is bare bones what you need to get PrometheOS running.
Entire parts list is as follows
1. This Carrier PCB
2. 0603 100 ohm Resistor Network (4 resistors in the package)
3. SOD-323 silicone diode (1N4148WS most common)
4. RP2040 from XIAO (Seeed Studio)
5. 2x6 female pin header

   

Submit Gerber file (zip) to your favorite PCB fab with following settings (I use [JLC](https://jlcpcb.com) or [Oshpark](https://oshpark.com/)):

- 2 Layer
- 1.2 or 1.6mm thickness
- FR4 Material (Basic Fiberglass)
- HASL or OSP surface finish (HASL is best and comes in lead free but will be more expensive by a small amount)
- 1 oz copper
- Tented VIA


**Changing or upgrading any of those settings may raise the PCB cost significantly

For help or questions come to the [XBOX-SCENE discord](https://discord.gg/B7nzjf7P64)

Assembled pictures placeholder
