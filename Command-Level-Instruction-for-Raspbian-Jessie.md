# Change directory to `/home/pi`.
```
cd /home/pi
```

# Update and upgrade packages.
```
yes | sudo DEBIAN_FRONTEND=noninteractive apt-get -yq update
yes | sudo DEBIAN_FRONTEND=noninteractive apt-get -yq upgrade
```

# Make shell scripts to be executable.
```
sudo chmod +x /home/pi/pedge/script/raspbian_jessie/*
```

# Prevent screen saver.
### Configure `/etc/kbd/config`.
```
sudo sed -ie "s/BLANK_TIME=30/BLANK_TIME=0/g" /etc/kbd/config
sudo sed -ie "s/POWERDOWN_TIME=30/POWERDOWN_TIME=0/g" /etc/kbd/config
```

### Configure LightDM.
```
sudo sed -ie "s/###xserver-command=X/xserver-command=X -s 0 -dpms/g" /etc/lightdm/lightdm.conf
```

### Configure LXSession in `/etc/xdg/lxsession/LXDE-pi/autostart`.
```
sudo /bin/sh -c 'printf "\n@xset s noblank\n@xset s off\n@xset -dpms" >> /etc/xdg/lxsession/LXDE-pi/autostart'
```

### Configure LXSession in `/etc/xdg/lxsession/LXDE/autostart`.
```
sudo /bin/sh -c 'printf "\n@xset s noblank\n@xset s off\n@xset -dpms" >> /etc/xdg/lxsession/LXDE/autostart'
```

# Setup `cron`.
### Make launcher executable.
```
chmod +x /home/pi/pedge/launcher/raspbian_jessie.sh
```

### Add Cron job.
```
echo -e "$(sudo crontab -u root -l)\n@reboot sh /home/pi/pedge/launcher/raspbian_jessie.sh >/home/pi/log_pedge_cron 2>&1" | sudo crontab -u root -
```

# Setup `pyalsaaudio`.
### Update, upgrade, and install packages.
#### Update and upgrade packages.
```
yes | sudo DEBIAN_FRONTEND=noninteractive apt-get -yq update
yes | sudo DEBIAN_FRONTEND=noninteractive apt-get -yq upgrade
```
#### Install packages.
```
yes | sudo DEBIAN_FRONTEND=noninteractive apt-get -yq install gcc libasound2-dev python3-dev
```

### Download `pyalsaaudio` source codes.
```
git clone https://github.com/larsimmisch/pyalsaaudio.git
```

### Change directory to `/home/pi/pyalsaaudio`.
```
cd /home/pi/pyalsaaudio
```

### Compile `pyalsaaudio` source codes.
```
python3 setup.py build
```

### Install `pyalsaaudio` source codes.
```
python3 setup.py install
```

# Setup LIRC.
sudo /home/pi/pedge/script/raspbian_jessie/lirc.sh

# Setup PICamera.
sudo /home/pi/pedge/script/raspbian_jessie/picamera.sh

# Setup PyAudio.
sudo /home/pi/pedge/script/raspbian_jessie/pyaudio.sh

# Setup USB audio driver.
sudo /home/pi/pedge/script/raspbian_jessie/usb_audio_driver.sh

# Install packages from `pip3`.
```
yes | sudo pip3 install -r /home/pi/pedge/requirement/raspbian_jessie.txt
```

# Delete `pip` cache.
```
sudo rm -rf /home/pi/.cache/pip
```

# Reboot.
```
reboot
```