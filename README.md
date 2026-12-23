# Waveshare MI0801 Thermal Camera Module for the Raspberry Pi Pico

![Waveshare MI0801 Thermal Camera Module](thermal_cam.jpg)

---

This module provides an interface between a **Raspberry Pi Pico (1)** and the **MI0801 Thermal Camera Module** available from Waveshare. ([This One](https://www.waveshare.com/thermal-44-camera-module.htm?sku=31940)) This code is written using the **C programming language**, and is meant to be used in projects built on the standard **Raspberry Pi Pico SDK**.

While I have not tested it yet, there is no reason that this code could not easily be adapted to work with the Raspberry Pi Pico 2, or with a different camera using the same onboard image processor, the MI48xx.

This module provides access to the internal registers to be able to read and set any setting and mode available on the camera. There are a couple unexpected quirks with this camera that I didn't find mentioned in the datasheet that I will document here as well.

**Currently this is a work in progress; I have not fully tested all of the functions in the module, and I plan to include a few more functions later on. I will continue to maintain this repo until I feel I have worked all the kinks out. Let me know if you spot bugs.**

---

For more information, see the datasheets for the thermal camera (MI0801), the image processor chip (MI48xx), and Waveshares Wiki.

[Documentation](Documentation.md)  
[MI0801 Datasheet](https://files.waveshare.com/wiki/Thermal_Camera_Module/MI0801--Datasheet--v1.0.5.pdf)  
[MI48xx Datasheet](https://files.waveshare.com/wiki/Thermal_Camera_Module/MI48x3--Datasheet--v3.1.3..pdf)  
[Waveshare Wiki](https://www.waveshare.com/wiki/Thermal-Camera-Module)
