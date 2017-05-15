# Prevent screen saver
### Configure `/etc/kbd/config`
#### Software level instruction
* In terminal and run `sudo nano /etc/kbd/config`.
* Search for `BLANK_TIME=30` and replace it with `BLANK_TIME=0`.
* Search for `POWERDOWN_TIME=30` and replace it with `POWERDOWN_TIME=0`.
* Press CTRL + X, then press Y, then press ENTER..

### Configure LightDM
#### Software level instruction
* In terminal and run `sudo nano /etc/lightdm/lightdm.conf`.
* Search for `#xserver-command=X` and replace it with `xserver-command=X -s 0 -dpms`.
* Press CTRL + X, then press Y, then press ENTER..

### Configure LXSession in `/etc/xdg/lxsession/LXDE-pi/autostart`
#### Software level instruction
* In terminal and run `sudo nano /etc/lightdm/lightdm.conf`.
* Add these lines.
```
@xset s noblank
@xset s off
@xset -dpms
```
* Press CTRL + X, then press Y, then press ENTER..

### Configure LXSession in `/etc/xdg/lxsession/LXDE/autostart`
#### Software level instruction
* In terminal and run `sudo nano /etc/xdg/lxsession/LXDE/autostart`.
* Add these lines.
```
@xset s noblank
@xset s off
@xset -dpms
```
* Press CTRL + X, then press Y, then press ENTER..

# Setup `cron`
### Add Cron job
#### Software level instruction
* In terminal and run `sudo crontab -e`.
* Add this line.
```
@reboot sh /home/pi/pedge/launcher/raspbian_jessie.sh >/home/pi/log_pedge_cron 2>&1
```
* Press CTRL + X, then press Y, then press ENTER..

# Setup LIRC
### Configure boot setup
#### Software level instruction
* In terminal and run `sudo nano /boot/config.txt`.
* Add this line.
```
dtoverlay=lirc-rpi,gpio_in_pin=23,gpio_out_pin=22
```
* Press CTRL + X, then press Y, then press ENTER..

### Configure GPIO for IR transceiver
#### Software level instruction
* In terminal and run `sudo nano /etc/modules`.
* Add these lines.
```
lirc_dev
lirc_rpi gpio_in_pin=23 gpio_out_pin=22
```
* Press CTRL + X, then press Y, then press ENTER..

### Create local LIRC run commands
#### Software level instruction
* In terminal and run `sudo nano /home/pi/.lircrc`.
* Add these lines.
```
begin
    button = KEY_1
    config = KEY_1
    prog = pysoc
end
begin
    button = KEY_2
    config = KEY_2
    prog = pysoc
end
begin
    button = KEY_3
    config = KEY_3
    prog = pysoc
end
```
* Press CTRL + X, then press Y, then press ENTER..

### Create system - wide LIRC run commands
#### Software level instruction
* In terminal and run `sudo nano /etc/lirc/lircrc`.
* Add these lines.
```
begin
    button = KEY_1
    config = KEY_1
    prog = pysoc
end
begin
    button = KEY_2
    config = KEY_2
    prog = pysoc
end
begin
    button = KEY_3
    config = KEY_3
    prog = pysoc
end
```
* Press CTRL + X, then press Y, then press ENTER..

### Create hardware configuration
#### Software level instruction
* In terminal and run `sudo nano /etc/lirc/hardware.conf`.
* Add these lines.
```
########################################################
# /etc/lirc/hardware.conf
#
# Arguments which will be used when launching lircd
LIRCD_ARGS=\"--uinput\"
# Do not start lircmd even if there seems to be a good config file
# START_LIRCMD=false
# Do not start irexec, even if a good config file seems to exist.
# START_IREXEC=false
# Try to load appropriate kernel modules
LOAD_MODULES=true
# Run \"lircd --driver=help\" for a list of supported drivers.
DRIVER=\"default\"
# usually /dev/lirc0 is the correct setting for systems using udev
DEVICE=\"/dev/lirc0\"
MODULES=\"lirc_rpi\"
# Default configuration files for your hardware if any
LIRCD_CONF=\"\"
LIRCMD_CONF=\"\"
########################################################
```
* Press CTRL + X, then press Y, then press ENTER..

### Create IR dictionary
#### Software level instruction
* In terminal and run `sudo nano /etc/lirc/lircd.conf`.
* Add these lines.
```
# Please make this file available to others
# by sending it to <lirc@bartelmus.de>
#
# this config file was automatically generated
# using lirc-0.9.0-pre1(default) on Sat Jan  7 22:45:56 2017
#
# contributed by
#
# brand:                       /home/pi/lircd.conf
# model no. of remote control:
# devices being controlled by this remote:
#
begin remote
  name  pysoc
  bits           13
  flags RC5|CONST_LENGTH
  eps            30
  aeps          100
  one           924   840
  zero          924   840
  plead         970
  gap          113287
  toggle_bit_mask 0x0
      begin codes
          KEY_1                    0x1001
          KEY_2                    0x1002
          KEY_3                    0x1003
      end codes
end remote
```
* Press CTRL + X, then press Y, then press ENTER..

# Setup PICamera
### Configure boot setup
#### Software level instruction
* In terminal and run `sudo nano /boot/config.txt`.
* Remove this line.
```
start_x=0
```
* Add these lines.
```
start_x=1
gpu_mem=128
```
* Press CTRL + X, then press Y, then press ENTER..

# Setup PyAudio
### Configure `/home/pi/.bashrc` for PortAudio Stable version 19
#### Software level instruction
* In terminal and run `sudo nano /home/pi/.bashrc`.
* Add these lines.
```
LD_LIBRARY_PATH=\"/usr/local/lib\"
export LD_LIBRARY_PATH
LD_RUN_PATH=\"/usr/local/lib\"
export LD_RUN_PATH
PATH=$PATH:/usr/local/lib/
export PATH
```
* Press CTRL + X, then press Y, then press ENTER..

# Setup USB audio driver
### Create Alsa run command for system - wide USB audio driver
#### Software level instruction
* In terminal and run `sudo nano /etc/asound.conf`.
* Add these lines.
```
pcm.!default{
    type hw card 1
}
ctl.!default{
    type hw card 1
}
```
* Press CTRL + X, then press Y, then press ENTER..

### Create Alsa run command for local USB audio driver
#### Software level instruction
* In terminal and run `sudo nano /home/pi/.asoundrc`.
* Add these lines.
```
pcm.!default{
    type hw card 1
}
ctl.!default{
    type hw card 1
}
```
* Press CTRL + X, then press Y, then press ENTER..

### Configure Alsa for USB audio driver
#### Software level instruction
* In terminal and run `sudo nano /usr/share/alsa/alsa.conf`.
* Search for `defaults.ctl.card 0` and replace it with `defaults.ctl.card 1`.
* Search for `defaults.pcm.card 0` and replace it with `defaults.pcm.card 1`.
* Search for `defaults.pcm.device 0` and replace it with `defaults.pcm.device 1`.
* Search for `defaults.pcm.subdevice 0` and replace it with `defaults.pcm.subdevice -1`.
* Search for `defaults.pcm.subdevice 1` and replace it with `defaults.pcm.subdevice -1`.
* Press CTRL + X, then press Y, then press ENTER..