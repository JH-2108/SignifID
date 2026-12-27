# SignifID 
A custom designed PCB that combines a programmable USB portfolio card with NFC based mobile interaction in a credit card sized form factor. 

## Overview 
SignifID is a custom hardware project designed to make sharing a digital portfolio more convenient and accessible to every single device. 

The card has a microcontroller, an external flash storage, an NFC dynamic tag, and a PCB antenna coil into a compact ID sized PCB. It is also designed to interface with computers through the integrated USB-A edge contacts and interact with NFC enabled mobile devices through contactless communication. 

The goal is to create a physical identity card that bridges traditional contact based USB access and wireless NFC integration. 

## Features 
* Credit card sized
* Integrated USB-A edge connector
* STM32F072CBT6 microcontroller
* 16 MB external SPI flash storage
* ST25DV04K dynamic NFC tag
* Custom 13.56 MHz NFC PCB antenna coil
* 3.3V regulated power supply
* USB data-line ESD protection
* Status LED
* Compact two layer PCB layout

## Intended Operation
### USB interface 
The card is designed to connect directly to a compatible computer through its integrated USB edge connector. 
The STM32 microcontroller is intended to provide the USB interface and manage access to external flash storage. 

### NFC interface
The ST25DV04K provides the NFC interface for contactless interaction with compatible NFC enabled mobile devices.
The custom PCB antenna is designed for operation at 13.56MHz.
The intended functionality includes contactless interaction with a digital portfolio or identity page. 

## Project pictures 
**PCB**


**Schematics**

<img width="890" height="583" alt="image" src="https://github.com/user-attachments/assets/b6720f8c-d7bd-42de-b191-c9561d068a1a" />


**3D render**


**Physical build**
