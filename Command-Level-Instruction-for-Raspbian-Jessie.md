# Prevent screen saver
### Configure `/etc/kbd/config`
* `sudo nano /etc/kbd/config`.
* Search for `BLANK_TIME=30` and replace it with `BLANK_TIME=0`.
* Search for `POWERDOWN_TIME=30` and replace it with `POWERDOWN_TIME=0`.

### Configure LightDM
* `sudo nano /etc/lightdm/lightdm.conf`.
* Search for `#xserver-command=X` and replace it with `xserver-command=X -s 0 -dpms`.

### Configure LXSession in `/etc/xdg/lxsession/LXDE-pi/autostart`
* `sudo nano /etc/lightdm/lightdm.conf`.
* Add these lines.
```
@xset s noblank
@xset s off
@xset -dpms
```

### Configure LXSession in `/etc/xdg/lxsession/LXDE/autostart`
* `sudo nano /etc/xdg/lxsession/LXDE/autostart`.
* Add these lines.
```
@xset s noblank
@xset s off
@xset -dpms
```

# Setup `cron`
### Make launcher executable
```
chmod +x /home/pi/pedge/launcher/raspbian_jessie.sh
```