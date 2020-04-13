## 1st step:
---
sudo apt-get update

## 2nd step:
---
sudo apt-get install -y build-essential tk-dev libncurses5-dev libncursesw5-dev libreadline6-dev libdb5.3-dev libgdbm-dev libsqlite3-dev libssl-dev libbz2-dev libexpat1-dev liblzma-dev zlib1g-dev libffi-dev tar wget vim

wget https://www.python.org/ftp/python/3.8.2/Python-3.8.2.tgz

sudo tar xzf Python-3.8.2.tgz

sudo -s

apt install libssl-dev libncurses5-dev libsqlite3-dev libreadline-dev libtk8.5 libgdm-dev libdb4o-cil-dev libpcap-dev

cd

cd Python-3.8.2

sudo ./configure

sudo make

sudo make install

## Check Python Version:
---
python3 -V

## If python3 != 3.8.2, set symlink:
---
alias python3=python3.8

#### remove package:
---
sudo rm -f Python-3.8.2.tgz

## 3rd step:
---
sudo dpkg-reconfigure tzdata

sudo apt-get install -y python3.8-dev python3.8-setuptools python3.8-pip libfreetype6-dev libjpeg-dev build-essential python3.8-rpi.gpio

sudo pip3.8 install --upgrade setuptools pip wheel

sudo pip3.8 install --upgrade socketIO-client luma.oled

sudo apt-get install python3-pycurl

## 4th step:
---
git clone https://github.com/Maschine2501/Volumio-OledUI.git
 
chmod +x ~/Volumio-OledUI/oledui-nightly.py
 
sudo cp ~/Volumio-OledUI/oledui-nightly.service /lib/systemd/system/
 
sudo systemctl daemon-reload
 
sudo systemctl enable oledui-nightly.service

reboot



