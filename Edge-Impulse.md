## THIS PAGE IS A WORK IN PROGRESS

# Introduction

You need to make an Edge Impulse account (free and easy). The principle is that you connect your device to Edge Impulse, sample the necessary data (audio, visual, etc.) on the connected device and then easily pipe it to your account, train a model on Edge Impulse, and then can deploy the model back to your device. Deploying the model will download the trained model and let you use it offline and disconnected from the internet. I don't know if you can train a model by uploading data instead of connecting a device and recording it on the spot. I haven't looked into it but it feels like you should be able to.

# Usage

## Install Edge Impulse SW

[Edge Impulse Guide](https://docs.edgeimpulse.com/docs/edge-ai-hardware/cpu/raspberry-pi-4)

On Raspberry Pi 4B (1 GB):
```
sudo apt update
curl -sL https://deb.nodesource.com/setup_20.x | sudo bash -
sudo apt install -y gcc g++ make build-essential nodejs sox gstreamer1.0-tools gstreamer1.0-plugins-good gstreamer1.0-plugins-base gstreamer1.0-plugins-base-apps
sudo npm install edge-impulse-linux -g --unsafe-perm
```

The official instructions say ```curl ... setup_16.x ...``` but this was giving me warnings and errors about being an out of date version for the software. Instead I ran the recommended 20.x version that was suggested by the warning and that seemed to work. It did hang at one point in the process, but I just hard rebooted the RPi and ran the same commands over again and it worked the second time.

## Connect Device to Edge Impulse
This will connect the device to your Edge Impulse account to allow you to collect data through the device. Since the connection tries to link the camera and microphone by default, it will throw an error if you try to connect without either of those devices. You just have to specify which ones you want to ignore.
```
edge-impulse-linux --disable-camera
```

You will be prompted for an email and password that you use to sign in to your Edge Impulse account.

## Train
On Edge Impulse, you can select the device and start recording samples through your connected device.

## Deploy
Run a trained model directly on your device. This will start the model immediately and start inference.
https://docs.edgeimpulse.com/docs/run-inference/linux-eim-executable
```
edge-impulse-linux-runner
```

Download the model directly to your device to be used in a python script.
```
edge-impulse-linux-runner --download modelfile.eim
```

Run the model in a classify loop:
```
python classify.py modelfile.eim <recording device>
```


## Install the Edge Impulse SDK
This will let you use the model as part of a larger python project.
[Install Edge Impulse SDK](https://docs.edgeimpulse.com/docs/tools/edge-impulse-for-linux/linux-python-sdk)

