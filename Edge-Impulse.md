# Introduction

# Usage

## Connect Device and Install SW

[Edge Impulse Guide](https://docs.edgeimpulse.com/docs/edge-ai-hardware/cpu/raspberry-pi-4)

On Raspberry Pi Zero 2 W:
```
sudo apt update
curl -sL https://deb.nodesource.com/setup_20.x | sudo bash -
sudo apt install -y gcc g++ make build-essential nodejs sox gstreamer1.0-tools gstreamer1.0-plugins-good gstreamer1.0-plugins-base gstreamer1.0-plugins-base-apps
npm config set user root && sudo npm install edge-impulse-linux -g --unsafe-perm
```