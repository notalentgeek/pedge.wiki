# DigitalOcean Setup.
* Open web browser.
* Go to [https://www.digitalocean.com/](https://www.digitalocean.com/).
* Login into DigitalOcean with credentials from patron.
* Click "Create Droplet".
* Choose these options.
    * Distribution: Ubuntu 16.04.2 x64.
    * Choose size: $5/mo.
    * Choose a datacenter region: Amsterdam 2.
    * Add your SSH keys: lenovo-yoga-300-u
    * Choose hostname: <your name>.
* Click "Create".
* Wait until installation finished.
* Copy IP address.
* In terminal run this command `ssh root@<paste IP address>`.
* In terminal type "yes" then ENTER.
* In terminal run this command `adduser pedge`.
* In terminal type "asd" for password twice in invisible forms.
* In terminal type nothing then ENTER for all upcoming forms.
* In terminal run this command `usermod -aG sudo pedge`.
* In terminal run this command `su - pedge`.
* In terminal run this command `cd ~ && git clone https://github.com/notalentgeek/pedge --depth 1`.
* In terminal run this command `cd ~/pedge/script/ubuntu_1604_server && sudo ./setup.sh`.
* Wait during installation.
* In terminal type nothing then ENTER for all upcoming forms.
* Wait until installation finished.
* Open web browser.
* Go to [https://<paste IP address>:5000](https://<paste IP address>:5000) for web server.
* Go to [https://<paste IP address>:8080](https://<paste IP address>:8080) for database server.