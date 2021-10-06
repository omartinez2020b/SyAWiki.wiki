### Goal
The goal of this task was to setup the raspi with raspbian and have a first introduction to GPIOs and basic circuits.

### Installation
The installation of raspbian was fairly simple and without problems. Only to remark was that the normal iso didn't work for me, as I had to install the full version. Now I had the raspi up and running. 

### The electronics
The circuit is extremely simple, and I connected everything following the scheme straightforward. I put a resistance because it's on the scheme, but in my opinion it's not needed in this case. 

### The code
My program starts the GPIOS, tests different intensities for the led, and keeps blinking until a keyboard interruption. Then, it cleans the GPIOS and exit. I programmed it using vim and python3 as programming language. 

### Learnings
I had already worked with a raspi and gpios, so this was for me a refreshment. I remembered about the raspi's pinout. 

![GPIO-Pinout-Diagram-2](https://user-images.githubusercontent.com/90764547/136182122-6a1dc531-cdb5-4c7a-a3ab-c37b87b9e178.png)


