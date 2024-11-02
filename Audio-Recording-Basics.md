# Introduction:
Many Raspberry Pi projects require you to record and playback audio. For basic audio playback, the standard full size RPi (non-Zero model) has a 3.5 mm audio jack on the board, but for recording audio you need a HAT (Hardware Attached on Top), or a USB connected microphone. Setting up any attached device to work with your project sometimes requires more effort than simply plugging the device in which is what this section will discuss.

# Soundcard Hardware
There are a fair amount of options for sound recording hardware since you can connect microphones through USB.  Decent microphones that can provide quality enough audio at the typical "room-sized" distance for a good price are surprisingly difficult to find. Below are two options for microphone RPi HAT's.

Both the Seeed Studio and Adafruit HAT's seem to be based on the same architecture and seem to work with the same driver software. Their user guides may vary slightly, and they point to slightly different branches of the driver repo but I believe they are basically the same card under the hood with some minor cosmetic and functional differences. These installation instructions should cover the basics and be applicable to both cards.

## Seeed Studio 2-mic HAT
Seeed Studio has several HAT's with an increasing number of microphones and capability. The cheapest and smallest is the 2-mic HAT.

**TODO:** Attach datasheet so you know what pins are free when you plug in.

### Links:
* [Seeed Studio HAT](https://www.seeedstudio.com/ReSpeaker-2-Mics-Pi-HAT.html)  
* [Seeed Studio HAT Wiki](https://wiki.seeedstudio.com/ReSpeaker_2_Mics_Pi_HAT/)

## Adafruit 2-mic Voice Bonnet

### Links:
* [Adafruit HAT](https://www.adafruit.com/product/4757)  
* [Adafruit HAT Setup Guide](https://learn.adafruit.com/adafruit-voice-bonnet/audio-setup)

## USB Microphone

### Links:
* TODO: No options tested at this point.

# Set up Recording Device
Make sure the RPi is powered OFF before connecting the HAT to the RPi. For connecting a USB microphone it probably doesn't matter but it's best practice with a HAT to connect before powering on.

The audio HAT's will have a seperate input for power. The HAT will likely only require its own power source if you are using it to drive speakers or some other power hungry option. For recording audio, you're probably fine leaving this disconnected and letting the HAT get its power through the GPIO pins. If you are encountering issues where the RPi doesn't seem to be turning on, or is shutting off during operation, try powering the HAT independently.

Connect your microphone device and power on the RPi.

If you're using a USB Microphone, skip to the [Recording Basics](#Recording-Basics).

## Install the HAT Drivers
There are a couple of slightly different driver sets for running the HAT's. For background knowledge, these differences are explained below but if you just want to get things working then jump to the actual [installation](#Seeed-Hat-Driver-Installation).

### Background
Seeed Studio and Adafruit both make a HAT that seems to be nearly identical and based on the same architecture. Seeed Studio has a driver repository on GitHub, but it seems like it hasn't been updated in a while. That's not necessarily bad since it could mean that either everything is working and in a stable point, or it could mean that they've stopped developing the project.

The driver repository Adafruit points to in their user guide is a fork of the Seeed Studio driver repo. This fork appears to be maintained by an individual user but has more recent updates. Their [repo](https://github.com/HinTak/seeed-voicecard) is the one I recommend installing for both HAT's since it's what Adafruit points to and has more recent maintenance.

For reference, here are the HAT instructions for Adafruit and Seeed Studio:
* [Adafruit HAT Instructions](https://learn.adafruit.com/adafruit-voice-bonnet/audio-setup)
* [Seeed Studio HAT Instructions](https://wiki.seeedstudio.com/ReSpeaker_2_Mics_Pi_HAT_Raspberry/)

### Driver Installation
Open a command window in the Home location (```cd ~```). From, run either of the appropriate driver commands for the specific HAT. The only difference between these two drivers set is that the Adafruit bonnet requires a specific branch of the drivers repo. This is a single line difference in the form of a checkout command. I did test this and confirmed that the Adafruit bonnet will not work (it returns some hardware errors) unless it has the specified branch checked out.

### <a name="Seeed-Hat-Driver-Installation"></a>Seeed Studio 2-mic HAT
```
git clone https://github.com/HinTak/seeed-voicecard
cd seeed-voicecard
sudo ./install.sh
sudo reboot
```

### <a name="Adafruit-Hat-Driver-Installation"></a>Adafruit 2-mic Voice Bonnet
```
git clone https://github.com/HinTak/seeed-voicecard
cd seeed-voicecard
git checkout v6.6
sudo ./install.sh
sudo reboot now
```

Once rebooted, check to make sure the HAT shows up. This should list all available sound recording devices.
```
arecord -l
```

You should see something like "seeed2micvoicec" listed under the recording devices.


## PyAudio
While not part of the drivers needed to use the microphone, it's recommended to install some system packages that will let you use the Python "PyAudio" library since there's a good chance that any Python program doing audio is going to use "PyAudio". Without installing these, you'll get a "portaudio" error when attempting to ```pip install pyaudio```. 

Install portaudio packages.
```
sudo apt install portaudio19-dev python3-pyaudio
```

For the same reasons, install "ffmpeg". This will let you load and transcribe a .flac file which is a common audio file type.
```
sudo apt install ffmpeg
```

# <a name="Recording-Basics"></a>Recording Basics
Before connecting any device, look at the current options for recording and playing audio. Connected audio hardware can be named non-intuitively so it helps to see all the devices before connecting anything so that added hardware is more obvious.

## List all Playback Devices
```
aplay --list-devices
```

## List all Recording Devices
```
arecord --list-devices
```

These commands will display all hardware devices connected to your system. The output typically looks something like this:
```
**** List of CAPTURE Hardware Devices ****
card 0: ALSA [bcm2835 ALSA], device 0: bcm2835 ALSA [bcm2835 ALSA]
  Subdevices: 7/7
  Subdevice #0: subdevice #0
card 1: seeed2micvoicec [seeed-2mic-voicecard], device 0: bcm2835-i2s-wm8960-hifi wm8960-hifi-0 [bcm2835-i2s-wm8960-hifi wm8960-hifi-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
card 2: Device [USB Audio Device], device 0: USB Audio [USB Audio]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
```

Each line under "List of CAPTURE Hardware Devices" represents a device that can be used for recording. The information includes the card number and device number.

## Specify the Recording Device
Once you've identified the correct device from the list, you can specify it in arecord using the --device option. The general format to specify the device is:
```
--device=plughw:<card>,<device>
```
Where <card> and <device> are the numbers corresponding to the card and device you want to use from the arecord --list-devices output.

## Example
If you want to use the "seeed-2mic-voicecard" from the example output above, which is card 1, device 0, you would use:
```
arecord --device=plughw:1,0
```

## Additional Parameters
When recording, you can also specify other parameters such as the duration, format, and sample rate. Here is an example of recording with these specifications:
```
arecord --device=plughw:1,0 --duration=5 --format=S16_LE --rate=16000 test.wav
```
The final argument is the path to the save file ("test.wav").

[Here](https://www.geeksforgeeks.org/arecord-command-in-linux-with-examples/) is a more comprehensive list of different parameters that can be adjusted.

# Sound Quality
I played around with the format and rate parameters. The single biggest impact on sound quality was definitely the rate. The default recording rate is 8000 Hz and there is a noticeable increase in quality moving up to 16000 Hz, and again to 32000 Hz. The tradeoff is probably a slower processing time (doubling the rate should double the data) downstream for your application. For example, a real-time voice to text transcriber might take longer if it has to use a 32000 Hz sample compared to an 8000 Hz because of the extra sound bytes that need to be handled, but I haven't tested this.

In principle there is a tradeoff between quality and speed that you will have to balance for your individual project needs. Typically, 16000 Hz is a safe compromise for sampling rate.

# Playback Basics
To play recorded audio, use the "aplay" command in much the same way as "arecord" by specifying the hardware device that you want to play audio through.

```
aplay --device=plughw:1,0 test.wav
```

It is important to note that often the gain (i.e. volume level) for playback is sometimes set to 0 by default for audio devices which would result in no noise when played. To adjust the gain (and many other hardware settings) for your audio hardware, use alsamixer.

```
alsamixer
```

The navigation through the alsamixer menu should be fairly straightforward: use the F# keys to select your hardware device and arrow keys to move across options and adjust levels. Depending on your speakers and sound hardware, finding the right volume level may involve some trial and error or investigation.

![Alsa Mixer](./Images/AudioDevicesSetup/alsamixer.PNG)

# Supplemental Notes:

## TODO: THIS SECTION IS A WORK IN PROGRESS

All the following are notes on setting the a specific audio device as the default for the RPi. I had issues with these instructions and I'm not sure they're actually needed but they're here for posterity.

### Enabling Recording Device Hardware:
The following information generated from Chat GPT4.

**User**: *I have a raspberry pi 4B.  I added a Seeed Studio 2 speaker mic HAT to the raspberry pi.  How do I enable the HAT on the pi and what config files do I edit to make this HAT the default recording hardware for the Raspberry Pi?*

**Chat GPT4:** To enable the Seeed Studio 2-Mic HAT on your Raspberry Pi 4B and set it as the default recording hardware, you'll need to follow a series of steps. These steps typically involve installing necessary drivers, configuring audio settings, and editing certain configuration files. Here's a general guide to get you started:

1. **Update Your Raspberry Pi:**
   First, make sure your Raspberry Pi is up to date. Open a terminal and run:
   ```bash
   sudo apt-get update
   sudo apt-get upgrade
   ```

2. **Install the Seeed Studio 2-Mic HAT drivers:**
   Seeed Studio usually provides a script or commands to install the necessary drivers for their HATs. You can find these instructions on their website or in the documentation that came with the HAT. The installation command is generally something like this:
   ```bash
   git clone https://github.com/respeaker/seeed-voicecard.git
   cd seeed-voicecard
   sudo ./install.sh
   sudo reboot
   ```

   **USER NOTE:** For this block of code to install the drivers, see the section below on Seeed Hardware Setup instead. I think that driver set is more up to date than GPT's suggestion. Both would probably work.

3. **Verify the Installation:**
   After rebooting, check if the HAT is recognized by running:
   ```bash
   arecord -l
   ```
   This command lists all recording hardware. You should see the Seeed 2-Mic HAT listed.

4. **Set the 2-Mic HAT as the Default Recording Device:**
   To make the 2-Mic HAT the default recording device, you'll need to edit the `.asoundrc` file in your home directory. If this file doesn't exist, you'll create it.
   ```bash
   nano ~/.asoundrc
   ```
   Then, add the following configuration:
   ```bash
   pcm.!default {
       type asym
       playback.pcm {
           type plug
           slave.pcm "hw:0,0"
       }
       capture.pcm {
           type plug
           slave.pcm "hw:1,0"  # Adjust the card and device number based on your arecord -l output
       }
   }
   ```

5. **Adjust the ALSA Mixer Controls:**
   Use `alsamixer` to adjust the volume and capture settings:
   ```bash
   alsamixer
   ```
   Make sure to select the Seeed 2-Mic HAT and adjust the settings as needed.

6. **Test the Recording:**
   To test if everything is set up correctly, you can record a short audio clip:
   ```bash
   arecord -D plughw:1,0 -d 5 test.wav
   ```
   Replace `1,0` with the card and device number of your 2-Mic HAT if different. The `-d 5` option specifies a 5-second recording. Play the recording with:
   ```bash
   aplay test.wav
   ```

7. **Additional Configuration:**
   If you are using applications that rely on PulseAudio, you might need to configure PulseAudio to use the HAT as the default device. This can be done by editing the `/etc/pulse/default.pa` file.

Remember, these instructions are quite general. For specific details, especially regarding the driver installation for the Seeed Studio 2-Mic HAT, it's important to refer to the official documentation provided by Seeed Studio. Some steps might slightly vary depending on the specific version of the Raspberry Pi OS and the HAT firmware.

**User:** *Instead of editing the .asoundrc file, can I edit the "asound.config" file?  What is the difference between the ".asoundrc" file and the "asound.config" file?*

Yes, you can edit the `asound.conf` file instead of the `.asoundrc` file, and it's important to understand the difference between these two.

1. **`.asoundrc`:**
   - The `.asoundrc` file is a user-specific ALSA (Advanced Linux Sound Architecture) configuration file. It's typically located in a user's home directory (`~/.asoundrc`).
   - This file is read by ALSA for the particular user who owns the file. It means the configurations set in `.asoundrc` apply only to the user account under which it is saved.
   - If each user on the system requires different ALSA settings, `.asoundrc` is used to set these preferences on a per-user basis.

2. **`asound.conf`:**
   - The `asound.conf` file serves a similar purpose but is system-wide. It is typically located in `/etc/` directory (`/etc/asound.conf`).
   - This file is read by ALSA for all users on the system. Any settings defined here apply globally, across all user accounts.
   - If you want to set default ALSA configurations that apply to all users on the system, you use `asound.conf`.

**Modifying `asound.conf` for the Seeed Studio 2-Mic HAT:**

To set the Seeed Studio 2-Mic HAT as the default recording device for the entire system, you can edit the `asound.conf` file. The process is similar to editing `.asoundrc`, but with system-wide implications:

1. Open the `asound.conf` file with a text editor (you'll need sudo privileges):
   ```bash
   sudo nano /etc/asound.conf
   ```

2. Add the configuration for the Seeed Studio 2-Mic HAT, similar to what you would add in `.asoundrc`:
   ```bash
   pcm.!default {
       type asym
       playback.pcm {
           type plug
           slave.pcm "hw:0,0"
       }
       capture.pcm {
           type plug
           slave.pcm "hw:1,0"  # Adjust as necessary based on your system
       }
   }
   ```

   **USER NOTE:** The original settings for "slave.pcm" for "playback" and "capture" were originally "dmixed" and "array" respectively.

3. Save the file and exit the editor. You may need to restart the ALSA service or reboot the Raspberry Pi to apply these changes.

By editing `asound.conf`, you ensure that the Seeed Studio 2-Mic HAT is set as the default recording device for all users on your Raspberry Pi. Remember to always backup original configuration files before making changes.

---

**Chat GPT:** To ensure that your user account has the necessary permissions to access the audio hardware on your Raspberry Pi and to correctly configure your Python script to use the proper ALSA devices using PyAudio, follow these steps:

### Verifying User Permissions for Audio Hardware

1. **Check if Your User is in the Audio Group:**
   - Open a terminal and run the following command to see which groups your user belongs to:
     ```bash
     groups
     ```
   - Look for `audio` in the list. If it's not there, you need to add your user to the audio group.

2. **Add User to the Audio Group:**
   - If your user is not in the audio group, add them using this command:
     ```bash
     sudo usermod -a -G audio <username>
     ```
   - Replace `<username>` with your actual username.
   - Log out and log back in for the changes to take effect.
