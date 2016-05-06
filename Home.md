# The ARINC429 label detector wiki!

This project was initiated to generate discrete signals from an avionics ARINC 429 digital bus using no microcontroller.

## Hardware description
The board is 4 square-inches (2.8” x 1.4”). It is made of old fashioned through-hole components like CD4093 Schmidt trigger NAND gates and an NE555 timer.
![PCB Eagle Design](https://github.com/Art-ut-Kia/ARINC-429-label-377-or-000-detector/blob/master/Pictures-for-Wiki/Arinc429_Label_Detector.png)

## Schematics analysis
The operation principle is based on various Schmidt triggers, delays and flip-flops.
A first stage is made of two Schmidt trigger inverters (IC1A and IC1B) connected to the H and L lines of the ARINC bus through 22k resistors. The bus signals are swinging between -5V and +5V while the Schmidt trigger inverter gates are supplied between +5V and ground. The clamping diodes at the input of the CD4093 gates associated with the 22k resistors permits to eliminate the negative alternance. IC1A outputs ones, and IC2A outputs zeroes: 