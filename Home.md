# Welcome to the chirp-8 wiki!

This is the wiki page of chirp-8, another Java Chip-8 emulator/interpreter.

## Overview

Chirp-8 is another emulator/interpreter for the Chip-8 virtual machine written in Java. It is an improvement to my previous project where i implemented a crude Chip-8 emulator using documentation i found over the internet and analyzing other peoples implementations.

At this moment, it only emulates the instructions of the original language specification (i.e it does not emulate extensions).

This project is only intended as a learning experience for me in implementing system emulators, as well as a free time Hobby.

## Main features
* Swing interface for easy game selection and useful functions (it is an improvement from my previous release which was command line only).
* Real-time cpu speed tweaking: you can increase or decrease the cpu speed while executing the emulator pressing PageUp/PageDown buttons.
* Palette color selection: you can change the background and foreground colours. It is not something really impressive but it is not a bad feature to have!
* Emulation status view ("debugger"): you can see the cpu V registers, cpu frequency, program counter, Index register and executing opcode values. The memory dump in realtime is slow and needs improvement.
* Sound emulation: it just beeps!

## Screenshots

### Main window and menubar
![imagen](https://user-images.githubusercontent.com/43502194/168937217-f9293c50-6c37-4d25-b5e2-4f66e0264abd.png)

### Open file dialog with filters
![imagen](https://user-images.githubusercontent.com/43502194/168937903-15ea4282-29b5-4f1d-b908-587fcb283ac8.png)

### Playing Astrododge
![imagen](https://user-images.githubusercontent.com/43502194/168938328-0ebab3aa-7739-4bb1-be7e-b6ea4d101cc1.png)

### Color Palette selection
![imagen](https://user-images.githubusercontent.com/43502194/168939406-54145520-3350-4bec-8598-66c9327d97b3.png)

### Emulator status dialog
![imagen](https://user-images.githubusercontent.com/43502194/168940972-eadc21ca-7240-44c1-8a74-3dd37470207e.png)

## Credits

Here i will add any reference material i used to help me in developing Chirp-8. This includes other peoples work, tutorials i found and general documentation on CHIP-8 language and specific machine implementations.