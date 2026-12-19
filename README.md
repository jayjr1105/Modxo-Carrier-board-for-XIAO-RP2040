Modxo carrier board for use with the [Seeed XIAO RP2040](https://www.seeedstudio.com/XIAO-RP2040-v1-0-p-5026.html) board (avoid the RP2040 plus and RP2350 boards as they are untested)

<img width="1627" height="1113" alt="2026-12-18_09-46" src="https://github.com/user-attachments/assets/e169ac88-bd85-4049-9464-9e8ea88fbdcb" />
<img width="1626" height="1113" alt="2026-12-18_09-44" src="https://github.com/user-attachments/assets/a85d3ba3-c83f-40a9-852f-ab9c5d4885df" />
<img width="1627" height="1113" alt="2026-12-18_09-45" src="https://github.com/user-attachments/assets/702a150a-f786-4bb7-afe9-e2f0207a8535" />


Follow original Modxo notes for flashing firmware but the file you want should go something like this "XIAO-RP2040 Prometheos V1.x.x.uf2" (download from [Pandora](https://github.com/Team-Resurgent/Pandora) or [here](https://digiex.net/threads/prometheos-1-6-0-download-open-source-modchip-os-for-the-original-xbox.19144/))

<img width="682" height="460" alt="2026-12-17_09-05" src="https://github.com/user-attachments/assets/4d8d748c-fa3a-4b89-8f70-7eddb5eb469a" />

https://github.com/Team-Resurgent/Modxo

Assembly and installation:
Assembly was meant to be simple and straight forward.  I removed all components that were unnecessary for booting a custom BIOS or pre-boot environment.  This is bare bones what you need to get PrometheOS running.
Entire parts list is as follows
1. This Carrier PCB
2. 0603 100 ohm Resistor Network (4 resistors in the package)
3. SOD-323 silicon diode (1N4148WS most common)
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

<img width="901" height="765" alt="image" src="https://github.com/user-attachments/assets/6245eb2d-1f79-42ff-93d3-4173a8ae6726" />
<img width="1323" height="962" alt="image" src="https://github.com/user-attachments/assets/dcf13788-126a-44ef-bc52-314223c64b75" />


