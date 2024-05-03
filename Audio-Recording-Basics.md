## THIS PAGE IS WORK IN PROGRESS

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

# Setup Recording Device
Make sure the RPi is powered OFF before connecting the HAT to the RPi. For connecting a USB microphone it probably doesn't matter but it's best practice with a HAT to connect before powering on.

The audio HAT's will have a seperate input for power. The HAT will likely only require its own power source if you are using it to drive speakers or some other power hungry option. For recording audio, you're probably fine leaving this disconnected and letting the HAT get its power through the GPIO pins. If you are encountering issues where the RPi doesn't seem to be turning on, or is shutting off during operation, try powering the HAT independently.

Connect your microphone device and power on the RPi.

If you're using a USB Microphone, skip to the "Audio Recording Basics" section.

## Install the HAT Drivers
There are a couple of slightly different driver sets for running the HAT's. For background knowledge, these differences are explained below but if you just want to get things working then jump to [Install the HAT drivers](#Install-the-HAT-drivers).

### Background
Seeed Studio and Adafruit both make a HAT that seems to be nearly identical and based on the same architecture. Seeed Studio has a driver repository on GitHub, but it seems like it hasn't been updated in a while. That's not necessarily bad since it could mean that either everything is working and in a stable point, or it could mean that they've stopped developing the project.

The driver repository Adafruit points to in their user guide is a fork of the Seeed Studio driver repo. This fork appears to be maintained by an individual user but has more recent updates. Their [repo](https://github.com/HinTak/seeed-voicecard) is the one I recommend installing for both HAT's since it's what Adafruit points to and has more recent maintenance.

For reference, here are the HAT instructions for Adafruit and Seeed Studio:
* [Adafruit HAT Instructions](https://learn.adafruit.com/adafruit-voice-bonnet/audio-setup)
* [Seeed Studio HAT Instructions](https://wiki.seeedstudio.com/ReSpeaker_2_Mics_Pi_HAT_Raspberry/)

### <a name="Install-the-HAT-drivers"></a>Install the HAT drivers
Open a command window in the Home location (```cd ~```).
```
git clone https://github.com/HinTak/seeed-voicecard
cd seeed-voicecard
sudo ./install.sh
sudo reboot now
```

Once rebooted, check to make sure the HAT shows up. This should list all available sound recording devices.
```
arecord -l
```

You should see something like "seeed2micvoicec" listed under the recording devices.


# Audio Recording Basics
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

## Sound Quality
I played around with the format and rate parameters. The single biggest impact on sound quality was definitely the rate. The default recording rate is 8000 Hz and there is a noticeable increase in quality moving up to 16000 Hz, and again to 32000 Hz. The tradeoff is probably a slower processing time (doubling the rate should double the data) downstream for your application. For example, a real-time voice to text transcriber might take longer if it has to use a 32000 Hz sample compared to an 8000 Hz because of the extra sound bytes that need to be handled, but I haven't tested this.

In principle there is a tradeoff between quality and speed that you will have to balance for your individual project needs. Typically, 16000 Hz is a safe compromise for sampling rate.

## Playback
To play recorded audio, use the "aplay" command in much the same way as "arecord" by specifying the hardware device that you want to play audio through.

It is important to note that often the gain (i.e. volume level) for playback is sometimes set to 0 by default for audio devices which would result in no noise when played. To adjust the gain (and many other hardware settings) for your audio hardware, use alsamixer.

```
alsamixer
```

The navigation through the alsamixer menu should be fairly straightforward: use the F# keys to select your hardware device and arrow keys to move across options and adjust levels. Depending on your speakers and sound hardware, finding the right volume level may involve some trial and error or investigation.

![Alsa Mixer](./Images/AudioDevicesSetup/alsamixer.PNG)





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

### Configuring PyAudio in Python Script

PyAudio is a Python library that interfaces with PortAudio for audio I/O. To use it for specifying input and output devices, you'll first need to make sure PyAudio is installed:

```bash
pip install pyaudio
```

#### Using PyAudio to Specify Devices

1. **List Available Devices:**
   - Use PyAudio to list all available audio devices. This will help you identify the device indices for your Seeed Studio 2-Mic HAT.

   ```python
   import pyaudio

   p = pyaudio.PyAudio()
   for i in range(p.get_device_count()):
       print(p.get_device_info_by_index(i))
   p.terminate()
   ```

2. **Identify the Device Indices:**
   - Run the above script to list all devices. Look for your Seeed Studio 2-Mic HAT in the output and note its input and output indices.

3. **Specify Devices in Your Script:**
   - When setting up the stream in PyAudio, specify the input and output device indices. For example:

   ```python
   import pyaudio

   # Set these variables to the correct device indices
   input_device_index = 2  # Replace with your input device index
   output_device_index = 3  # Replace with your output device index

   p = pyaudio.PyAudio()

   # For Recording
   stream = p.open(format=pyaudio.paInt16,
                   channels=1,
                   rate=44100,
                   input=True,
                   input_device_index=input_device_index,
                   frames_per_buffer=1024)

   # For Playback
   stream = p.open(format=pyaudio.paInt16,
                   channels=1,
                   rate=44100,
                   output=True,
                   output_device_index=output_device_index,
                   frames_per_buffer=1024)
   ```

   - In this example, replace `input_device_index` and `output_device_index` with the actual indices of your Seeed Studio 2-Mic HAT.

4. **Record and Play Audio:**
   - Use the `stream` object to read data for recording and write data for playback.
   - Here's an example of how you might record a short clip and then play it back:

   ```python
   # Record
   frames = []
   for _ in range(0, int(44100 / 1024 * 2)):  # Record for 2 seconds
       data = stream.read(1024)
       frames.append(data)

   # Stop Recording
   stream.stop_stream()
   stream.close()
   p.terminate()

   # Playback
   p = pyaudio.PyAudio()
   stream = p.open(format=pyaudio.paInt16,
                   channels=1,
                   rate=44100,
                   output=True,
                   output_device_index=output_device_index)

   for frame in frames:
       stream.write(frame)

   # Stop Playback
   stream.stop_stream()
   stream.close()
   p.terminate()
   ```

By following these steps, you should be able to verify the necessary permissions and correctly configure your Python script to use the specified ALSA devices with PyAudio for both input and output.

---

Currently getting some issues with PyAudio. Specifically getting a bunch of non-breaking errors/warnings about "ALSA lib ... capture slave is not defined" and other ALSA warnings and some "jack server ..." warnings.

These all start on the command:
```
import pyaudio

p = pyaudio.PyAudio()
```

**Chat GPT:** If the errors occur specifically when you execute `p = pyaudio.PyAudio()`, it indicates that the issue is likely related to the initialization of the PyAudio system and its interaction with the underlying audio drivers or configurations. This step in PyAudio attempts to interface with the ALSA backend (or whichever audio backend is configured on your system), so any misconfigurations or compatibility issues at this level can lead to errors.

Here are some steps to troubleshoot and potentially resolve this issue:

### 1. Verify PyAudio and PortAudio Installation:

- Ensure that PyAudio and its underlying library, PortAudio, are correctly installed. PyAudio is a Python binding for PortAudio, so any issues with PortAudio could manifest as errors in PyAudio.
- You might want to reinstall or update them:
  ```bash
  pip uninstall pyaudio
  sudo apt-get install portaudio19-dev
  pip install pyaudio
  ```

### 2. Check ALSA Configuration:

- As previously discussed, verify that your ALSA configuration (`asound.conf` or `.asoundrc`) is correctly set up, especially if your script is the first thing that interacts with the audio system after booting.
- Test your audio setup with ALSA tools (`arecord`, `aplay`) to ensure that the configuration is working outside of PyAudio.

### 3. Test with Different Audio Devices:

- Sometimes, specifying a different audio device in the ALSA configuration can help identify if the issue is with a specific device or the overall setup.
- If possible, try testing with a simple USB microphone or speakers to see if PyAudio initializes correctly with a different audio setup.

### 4. Explore PyAudio Initialization Options:

- PyAudio can sometimes be finicky with device initialization. You might try initializing it without immediately opening a stream:
  ```python
  import pyaudio
  p = pyaudio.PyAudio()
  p.terminate()  # Close it immediately to test initialization
  ```

### 5. Check for Conflicts with Other Audio Servers:

- Ensure that there are no conflicts with other audio servers like PulseAudio or JACK. If you have multiple audio servers running, they might interfere with PyAudio's ability to access the ALSA backend.

### 6. Look for System Logs:

- Check system logs for any additional information about the errors. The output from `dmesg` or the contents of `/var/log/syslog` might provide more clues.

### 7. Python Environment:

- Consider the Python environment you're using. Are you in a virtual environment, or is it the system-wide Python installation? Sometimes, library paths and dependencies can behave differently in different environments.

### 8. Seek Specific Support:

- If these steps don't resolve the issue, consider seeking support from the PyAudio community or the specific forums for the Seeed Studio 2-Mic HAT. They might have encountered similar issues and could have specific advice.

### 9. Alternative Libraries:

- If PyAudio continues to be problematic, you might explore alternative Python libraries for audio input and output that are compatible with your hardware, like `sounddevice` or `python-soundfile`.

These troubleshooting steps are aimed at isolating and resolving the issue with PyAudio initialization. The exact solution may depend on the specific configuration and environment of your Raspberry Pi.


# Notes:
