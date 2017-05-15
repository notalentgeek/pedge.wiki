# Change directory to `/home/pi`
```
cd /home/pi
```

# Update and upgrade packages
```
yes | sudo DEBIAN_FRONTEND=noninteractive apt-get -yq update
yes | sudo DEBIAN_FRONTEND=noninteractive apt-get -yq upgrade
```

# Prevent screen saver
### Configure `/etc/kbd/config`
#### Software level instruction
* In terminal run `sudo nano /etc/kbd/config`.
* Search for `BLANK_TIME=30` and replace it with `BLANK_TIME=0`.
* Search for `POWERDOWN_TIME=30` and replace it with `POWERDOWN_TIME=0`.
* Press CTRL + X, then press Y, then press ENTER.
#### Command level instruction
* In terminal run these commands. 
```
sudo sed -ie "s/BLANK_TIME=30/BLANK_TIME=0/g" /etc/kbd/config
sudo sed -ie "s/POWERDOWN_TIME=30/POWERDOWN_TIME=0/g" /etc/kbd/config
```

### Configure LightDM
```
sudo sed -ie "s/#xserver-command=X/xserver-command=X -s 0 -dpms/g" /etc/lightdm/lightdm.conf
```

### Configure LXSession in `/etc/xdg/lxsession/LXDE-pi/autostart`
```
sudo /bin/sh -c 'printf "\n@xset s noblank\n@xset s off\n@xset -dpms" >> /etc/xdg/lxsession/LXDE-pi/autostart'
```

### Configure LXSession in `/etc/xdg/lxsession/LXDE/autostart`
```
sudo /bin/sh -c 'printf "\n@xset s noblank\n@xset s off\n@xset -dpms" >> /etc/xdg/lxsession/LXDE/autostart'
```

# Setup `cron`
### Make launcher executable
```
chmod +x /home/pi/pedge/launcher/raspbian_jessie.sh
```

### Add Cron job
```
echo -e "$(sudo crontab -u root -l)\n@reboot sh /home/pi/pedge/launcher/raspbian_jessie.sh >/home/pi/log_pedge_cron 2>&1" | sudo crontab -u root -
```

# Setup `pyalsaaudio`
### Install packages
```
yes | sudo DEBIAN_FRONTEND=noninteractive apt-get -yq install gcc libasound2-dev python3-dev
```

### Download `pyalsaaudio` source codes
```
git clone https://github.com/larsimmisch/pyalsaaudio.git
```

### Change directory to `/home/pi/pyalsaaudio`
```
cd /home/pi/pyalsaaudio
```

### Compile `pyalsaaudio` source codes
```
python3 setup.py build
```

### Install `pyalsaaudio` source codes
```
python3 setup.py install
```

# Setup LIRC
## Install packages
```
yes | sudo DEBIAN_FRONTEND=noninteractive apt-get -yq install lirc liblircclient-dev
```

## Configure boot setup
```
sudo /bin/sh -c 'printf "\ndtoverlay=lirc-rpi,gpio_in_pin=23,gpio_out_pin=22" >> /boot/config.txt'
```

## Configure GPIO for IR transceiver
```
sudo /bin/sh -c 'printf ""\nlirc_dev\nlirc_rpi gpio_in_pin=23 gpio_out_pin=22"" >> /etc/modules'
```

## Create local LIRC run commands
```
sudo /bin/sh -c 'printf "\nbegin\n    button = KEY_1\n    config = KEY_1\n    prog = pysoc\nend\nbegin\n    button = KEY_2\n    config = KEY_2\n    prog = pysoc\nend\nbegin\n    button = KEY_3\n    config = KEY_3\n    prog = pysoc\nend" > /home/pi/.lircrc'
```

## Create system - wide LIRC run commands
```
sudo /bin/sh -c 'printf "\nbegin\n    button = KEY_1\n    config = KEY_1\n    prog = pysoc\nend\nbegin\n    button = KEY_2\n    config = KEY_2\n    prog = pysoc\nend\nbegin\n    button = KEY_3\n    config = KEY_3\n    prog = pysoc\nend" > /etc/lirc/lircrc'
```

## Delete hardware configuration
```
sudo rm /etc/lirc/hardware.conf
```

## Create hardware configuration
```
sudo /bin/sh -c 'printf "\n########################################################\n## /etc/lirc/hardware.conf\n#\n## Arguments which will be used when launching lircd\nLIRCD_ARGS=\"--uinput\"\n\n## Do not start lircmd even if there seems to be a good config file\n## START_LIRCMD=false\n\n## Do not start irexec, even if a good config file seems to exist.\n## START_IREXEC=false\n\n## Try to load appropriate kernel modules\nLOAD_MODULES=true\n\n## Run \"lircd --driver=help\" for a list of supported drivers.\nDRIVER=\"default\"\n## usually /dev/lirc0 is the correct setting for systems using udev\nDEVICE=\"/dev/lirc0\"\nMODULES=\"lirc_rpi\"\n\n## Default configuration files for your hardware if any\nLIRCD_CONF=\"\"\nLIRCMD_CONF=\"\"\n########################################################" > /etc/lirc/hardware.conf'
```

## Delete IR dictionary
```
sudo rm /etc/lirc/lircd.conf
```

## Create IR dictionary
```
sudo /bin/sh -c 'printf "\n## Please make this file available to others\n## by sending it to <lirc@bartelmus.de>\n#\n## this config file was automatically generated\n## using lirc-0.9.0-pre1(default) on Sat Jan  7 22:45:56 2017\n#\n## contributed by \n#\n## brand:                       /home/pi/lircd.conf\n## model no. of remote control: \n## devices being controlled by this remote:\n#\nbegin remote\n  name  pysoc\n  bits           13\n  flags RC5|CONST_LENGTH\n  eps            30\n  aeps          100\n  one           924   840\n  zero          924   840\n  plead         970\n  gap          113287\n  toggle_bit_mask 0x0\n      begin codes\n          KEY_1                    0x1001\n          KEY_2                    0x1002\n          KEY_3                    0x1003\n      end codes\nend remote" > /etc/lirc/lircd.conf'
```

## Stop LIRC service
```
sudo /etc/init.d/lirc stop
```

## Start LIRC service
```
sudo /etc/init.d/lirc start
```

# Setup PICamera
## Configure boot setup
```
sudo sed -ie "/start_x=0/d" /boot/config.txt
sudo /bin/sh -c 'printf "\nstart_x=1\ngpu_mem=128" >> /boot/config.txt'
```

# Setup PyAudio
## Update and upgrade packages
```
yes | sudo DEBIAN_FRONTEND=noninteractive apt-get -yq update
yes | sudo DEBIAN_FRONTEND=noninteractive apt-get -yq upgrade
```

## Install packages
```
yes | sudo DEBIAN_FRONTEND=noninteractive apt-get -yq install python-dev python-pip python3-dev python3-pip
```

## Download PortAudio Stable version 19 source codes
```
wget http://www.portaudio.com/archives/pa_stable_v19_20140130.tgz -P /home/pi
```

## Extract PortAudio Stable version 19 source codes
```
tar xf /home/pi/pa_stable_v19_20140130.tgz -C /home/pi
```

## Change directory to `/home/pi/portaudio
```
cd /home/pi/portaudio
```

## Configure PortAudio Stable version 19
```
./configure
```

## Compile PortAudio Stable version 19
```
make
```

## Install PortAudio Stable version 19
```
sudo make install
```

## Change directory to `/home/pi`
```
cd /home/pi
```

## Configure `/home/pi/.bashrc` for PortAudio Stable version 19
```
sudo /bin/sh -c 'printf "\nLD_LIBRARY_PATH=\"/usr/local/lib\"\nexport LD_LIBRARY_PATH\nLD_RUN_PATH=\"/usr/local/lib\"\nexport LD_RUN_PATH\nPATH=$PATH:/usr/local/lib/\nexport PATH" >> /home/pi/.bashrc'
```

## Install PyAudio package from `pip`
```
sudo pip install pyaudio
```

## Install PyAudio package from `pip3`
```
sudo pip3 install pyaudio
```

## Delete `pip` cache
```
sudo rm -rf /home/pi/.cache/pip
```

# Setup USB audio driver
## Create Alsa run command for system - wide USB audio driver
```
sudo /bin/sh -c 'printf "\npcm.!default{\n    type hw card 1\n}\nctl.!default{\n    type hw card 1\n}" > /etc/asound.conf'
```

## Create Alsa run command for local USB audio driver
```
sudo /bin/sh -c 'printf "\npcm.!default{\n    type hw card 1\n}\nctl.!default{\n    type hw card 1\n}" > /home/pi/.asoundrc'
```

## Configure Alsa for USB audio driver
```
sudo sed -ie "s/defaults.ctl.card 0/defaults.ctl.card 1/g" /usr/share/alsa/alsa.conf
sudo sed -ie "s/defaults.pcm.card 0/defaults.pcm.card 1/g" /usr/share/alsa/alsa.conf
sudo sed -ie "s/defaults.pcm.device 0/defaults.pcm.device 1/g" /usr/share/alsa/alsa.conf
sudo sed -ie "s/defaults.pcm.subdevice 0/defaults.pcm.subdevice -1/g" /usr/share/alsa/alsa.conf
sudo sed -ie "s/defaults.pcm.subdevice 1/defaults.pcm.subdevice -1/g" /usr/share/alsa/alsa.conf
```

# Install packages from `pip3`
```
yes | sudo pip3 install -r /home/pi/pedge/requirement/raspbian_jessie.txt
```

# Delete `pip` cache
```
sudo rm -rf /home/pi/.cache/pip
```

# Reboot
```
reboot
```