```
If not done yet, set local system time zone:

sudo dpkg-reconfigure tzdata

Step 1:

sudo apt-get update
 
sudo apt-get install -y python-dev python-pip libfreetype6-dev libjpeg-dev build-essential python-rpi.gpio
 
sudo pip install --upgrade setuptools pip wheel
 
sudo pip install --upgrade socketIO-client-2 luma.oled

sudo apt-get install python-pycurl

### Step 1 needs to be done once, not every time you want to update.

Step 2:

git clone https://github.com/Maschine2501/Volumio-OledUI.git
 
chmod +x ~/Volumio-OledUI/oledui.py
 
sudo cp ~/Volumio-OledUI/oledui.service /lib/systemd/system/
 
sudo systemctl daemon-reload
 
sudo systemctl enable oledui.service

reboot
```

## installation steps (Update)

```
### for stable:

sudo systemctl disable oledui.service

sudo rm -r Volumio-OledUI