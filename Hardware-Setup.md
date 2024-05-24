# Introduction
Lets assume at this point, you have a Raspberry Pi (RPi) of some model and that you want actually start doing things with it. 

To do this, you will need to install a compatible operating system onto a micro SD card and then insert that into the RPi.

# Step 1: Buy a Micro SD Card

## Background
The RPi uses a micro SD card as its memory. You can't operate a pi without it.

Not all micro SD cards are compatible with the RPi. I recommend [this one](https://www.amazon.com/gp/product/B073K14CVB/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1).


You will also need a "micro sd card USB adapter". This will allow you to connect the micro SD card to your computer via USB port and then install an OS onto the card. Just search "micro sd card USB adapter" on Amazon.


### Description:

| Buy Item | Description |
|-|-|
| Micro SD Card | SanDisk 16 GB Ultra MicroSDHC UHS-I Memory Card, C10, U1, Full HD, A1, Micro SD Card |
| Micro SD Card USB adapter | Search on Amazon for generic type. |

## Details

### Memory Size:
I recommend using a card with at least **16 GB** of memory. 
* Micro SD cards are getting so cheap that finding a <16 GB might actually be difficult.
* Raspberry Pi OS will take up about 2 GB, so depending on the amount of content you add for your projects having some extra space is never a bad idea.
* Anything >64 GB is likely excessive and there are more restrictions on compatible cards as the size increases past 64 GB.
* 16 GB is a good tradeoff in terms of capacity vs. price, but ultimately buy what you need.

### Compatibility:
[Here](https://elinux.org/RPi_SD_cards) is a list of cards and whether or not they are compatible with a RPi. This list is very detailed, but not comprehensive and is probably more information than you need or want. If a card isn't on that list it could still work, and if it is on the list it's possible it has problems. It's a little hit or miss. You typically won't go wrong with a medium sized, name brand (SanDisk, Samsung, EVO, etc.) card.

[Here](https://www.raspberrypi.org/documentation/installation/sd-cards.md) is more information regarding micro SD Cards from the Raspberry Pi Foundation.

# Step 2: Install the Operating System
To actually use your RPi, you will need to load an OS onto the micro SD card, and then connect that card to the RPi. This memory card will serve as the Hard Drive and contain the Operating System.

## Download and Install "Raspberry Pi Imager"

### Windows:
Download [here](https://www.raspberrypi.com/software/).

### Linux:
```
sudo apt install rpi-imager
```

Note that the most recent version on Linux may not be the most recent release on GitHub. Linux distributions like Mint prioritize stability, so they typically do not immediately update to the latest version of a software package. Instead, they continue to provide a version that has been tested and deemed stable for their release cycle.

If you want to install the latest from the RPi Imager GitHub release page [here](https://github.com/raspberrypi/rpi-imager/releases), do the following:
```
wget [URL to .deb file]
sudo dpkg -i [Downloaded .deb file]
sudo apt-get install -f  # To fix any dependency issues
```

## Connect the micro SD card to Computer
Connect the micro SD card to your computer using a micro SD card to USB adapter.

## Use Raspberry Pi Imager to Install the OS
Run the Raspberry Pi Imager.

### General Settings:
There are some initial settings (described below) that you must enter.

| Setting | Description |
|-|-|
| Raspberry Pi Device* | The specific hardware model. |
| Operating System** | Choose Raspberry Pi OS. But there are other options for advance users. |
| Storage | The micro SD card you're flashing. |

\*If you don't know what what model of RPi you have, it should be written on the board itself as a silkscreen somewhere. You could also figure it out from pictures of the different layouts [here](https://www.raspberrypi.com/products/).

\**Make sure to choose an OS that is compatible with your hardware. Certain models have different architecture requirements (i.e. 32 vs. 64 bit).

![ImagerHome](./Images/FirstTimeSetup/ImagerHome.PNG)

### Additional Settings:
Installing the OS is a good opportunity to change some useful settings from the defaults. Navigate to these additional settings by working your way through the Installer menus. It should be fairly obvious as you go through the installer steps where the opportunities to change some defaults are.

| Setting | Description |
|-|-|
| Set Username and Password | Always good to change this from the factory defaults. |
| **Configure LAN** | Enables default connection to your WiFi on start. |
| **Enable SSH** | Needed for connecting to the RPi in "headless" mode. |
| **Set hostname** | Can be useful if you are trying to find your Pi on your WiFi network. |

Some of these settings (**bolded**) are needed for connecting to the RPi in "headless" mode (without connecting a monitor or keyboard). If you plan on connecting to the RPi with a plug-in keyboard and monitor, then you could always change these later in normal menu settings.

![ImagerOsCustomization](./Images/FirstTimeSetup/ImagerOsCustomization.PNG)

## Finish the Installer
Start the flashing after adjusting all the settings as needed. It can take around 10 minutes to finish.

At the end, I sometimes have gotten pop-ups saying that my computer wants to "format the drive" or something similar. I ignore those and close them out.

Your micro SD card is now ready. Insert it into the RPi and power it on.

# Issues
For reasons I'm still not sure of, I have sometimes had issues with flashing the SD card and getting it to connect to my wifi network on startup (headless mode). I don't know why this happens. I tried both a slightly older RPi Imager on Linux (1.7.2) and the most recent on Windows (1.8.5), and in both cases the flashed card started the RPi fine (and I could check this by connecting directly via peripherals) but didn't connect to wifi. 

I just kept repeating the process and eventually it worked. I may have changed one of those optional settings that shouldn't have made a difference, but maybe it did? This bears further investigation.