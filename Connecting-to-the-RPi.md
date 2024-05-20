# Introduction
Your memory card and Raspberry Pi (RPi) are good to go and you're ready to power on the RPi and get started. By the end of this page, you should be able to log in have access to the RPi main menu.

### Side Note:
Adafruit has a really nice guide with some overall RPi health information [here](https://learn.adafruit.com/raspberry-pi-care-and-troubleshooting/do-this-first). It has details on troubleshooting the RPi when it's not booting correctly, first time connection (which has overlap with this guide) etc.

# Power Supply
Don't skimp on the power supply. The RPi connects to power via either a micro-usb or a USB C power cable (depending on model). The RPi requires a suprising amount of current when running at full blast. If you're using a generic power supply (like a phone charger), it's possible that the current supply isn't high enough. If it's too low, the RPi will notice and will either not turn on, will appear to turn on but not really connect to anything, may turn on and give a power warning in the boot up screen, or may do something else faulty.

Most power adapters have the Amp rating on the adapter in tiny text. 2.5 Amps is okay for most older Pi's (RPi Zero and some older models) but 3 Amps is suggested for the RPi 4, and 5 Amps is suggested for the RPi 5. It may be difficult to find a generic 5 Amp power supply because sometimes they are less common, and also sometimes labeled by Watts instead of Amps. A 27 Watt power supply should be around 5 Amps for a RPi. The other option is to buy an official RPi Model 5 power supply.

See the [Raspberry Pi Homepage Hardware](https://www.raspberrypi.com/products/) for the specific power requirements for each.

# Connect to the RPi
Now that the RPi is powered with an OS installed, connect to it.

There are 2 main options to connect.
1. With peripherals.
    * Physically plug in a mouse, keyboard, and monitor to the RPi.
    * This is the smoothest connection in terms of operating the RPi.
    * Depending on the RPi model, you may need certain special connectors (micro-HDMI, mini-HDMI, etc. adapters) to connect a monitor.
0. Without peripherals (recommended).
    * Also known as **"headless mode"**, this connects remotely to the RPi using another computer.
    * You don't need to plug in mouse or keyboard or anything other than power.
    * It's nice because you don't have to keep switching between your main computer and the RPi if you need constant access to both.
    * It will likely be a little bit laggy because even the best Remote Desktop Connections never seem to work super smoothly.
        * This lag is annoying but tolerable for most things I do, and is worth being able to use your single main computer to do all the work in 
my mind.
        * The more modern and powerful your RPi model is, the less lag there appears to be.
            * Lag on the RPi Zero W Model 2 was noticeable, but on Model 4B was practically non-existent.

If you connect via peripherals, simply plug in all your items, connect the RPi to power, and log on using the username and password you set when configuring the OS in Raspberry Pi Imager.

Continue Reading for Headless Mode instructions.

## Determine the IP Address
If you've set the RPi to automatically connect to your WiFi (from changing the settings when flashing the OS via Raspberry Pi Imager - discussed in "First Time Setup") then you will be able to detect the Raspberry Pi connected to your network.

Use an IP scanner (looks for all objects connected to your current network) to list all the connected devices. [Advanced IP Scanner](https://www.advanced-ip-scanner.com/) is a good option to install.

After downloading, installing, and running the IP Scanner, you should notice an RPi connected device. 

**IMPORTANT**: Be sure to set the port range that you are scanning to the full range (1-255). The default scan range for Advanced IP Scanner I believe was a subset of the full possible range, and the RPi device did not show up until the search range was expanded.

![IpScanner](./Images/FirstTimeConnecting/IpScanner.png)

When flashing the OS, you also had the option to set the name of the RPi. Look for this name in the IP Scan results.

Now that the IP Address is known, connect to the RPi via SSH.

## Connect via SSH
The SSH connection is a basic command line connection to the RPi. The Remote Desktop connection (which allows the typical desktop interface seen on most computers) is disabled by default. We connect via SSH first (which we can enable when flashing the OS) to then enable the VNC connection which will *then* allow us to connect to a Remote Desktop session.

**PuTTY** is a basic SSH tool.

Download [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) which will enable you to connect to the RPi if you know the IP address, username, and password (defaults).

Open a session of PuTTY. 

![image](./Images/FirstTimeConnecting/PuTTY.png)

Enter the IP address for the Host Name (making sure that the "Connection Type" is SSH) and then hit "Open". It may hit you with some warning about the security of the device. Select "Connect Once" if this pops up - we should only need to connect via PuTTY this one time.

### Log in:
If you connect successfully, you should see a terminal interface pop up asking you to log in. Log in with the name and password you set when flashing the OS.

**Note:** When typing in the password to the terminal, you may not see any characters appear, but it is actually registering your password.

Once you log in, you should see a terminal with a prompt like this:
```
pi@raspberrypi:~ $ 
```

## Connect via SSH in Microsoft Visual Studio Code
As a side note, on newer models of the RPi (possibly >= Model 4) VS Code can connect via SSH. See [here](https://code.visualstudio.com/docs/remote/ssh) for instructions. For someone doing development work, this is really nice as it gives a much smoother connection (no Desktop Interface rendering required) as well as access to a great IDE for writing software.

If you already have VNC enabled or you don't care about the desktop interface, this is a great option. I typically connect once through PuTTY SSH to enable VNC, and then from there on connect via:
1. VNC: when I need to navigate the folder structures or interact with applications via the RPi desktop. 
0. VS Code SSH: when I need to actually write software in a repo on the RPi.
    * Note that certain Pi models (RPi Zero 2 W) may have issues with VS Code SSH. I was trying to install packages on the RPi Zero 2 W while SSH-ing through VS Code and the Pi was crashing. Switching to VNC to install seemed to fix the issue.

## Connect via VNC
Once you have connected to the RPi terminal via PuTTY, it's time to turn on VNC.

VNC (Virtual Network Computing) is a graphical desktop sharing system. It allows you to operate the RPi (a separate and disctinct computer) through a window on a different computer. You start up a VNC viewer and you have a portal to working on your RPi like you normally work on your main computer.

### Enable VNC in the Configuration Menu:
```
pi@raspberrypi:~ $ sudo raspi-config
```

1. Select **Interface Options**.
0. Select **VNC**.
0. Enable the VNC server (yes).
0. Finish.

### Install a VNC Viewer on your main computer:

Download and install a VNC Viewer application. There's several out there - haven't tested them all but [Real VNC Viewer](https://www.realvnc.com/en/connect/download/viewer/) has always worked decently for my needs. Copying files between the RPi and the desktop is a little more complicated than it needs to be but I haven't bothered to switch to a different app so far. 

**Note:** There is an option to download the VNC Viewer for Windows or for Raspberry Pi at the link above. Download whatever version OS your main (non-RPi) computer is, as this is the machine that will be running the app to connect to the RPi.

### Connect a VNC session:
This section is more geared towards how the Real VNC viewer app works, but they should be generic to all viewer applications.

In your VNC Viewer application, create a new connection. You should be prompted to add the IP address or the name of the device (similar to the PuTTY connection).

Once you add the connection, activate it. You should get a prompt for the user name and password for the device (which you set when flashing the OS). If you didn't set it, the default username and password for all RPi's are:

| Key | Default Value |
|-|-|
| Username | pi |
| Password | raspberry |

You may get some warnings about connecting to a new device, or making sure it's secure, etc. Accept/acknowledge these - it's fine.

If you connect successfully, you should see a desktop window pop up which is your connection to the RPi.

**Note:** You may have to play around with the Viewer settings to adjust the color, size of the window, etc. when connecting a VNC session. The default seems to be a super tiny window with sometimes a weird color palette. See your VNC Viewer app's documentation for more instructions. 