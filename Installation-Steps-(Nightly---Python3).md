sudo apt-get update

sudo apt-get install build-essential checkinstall

sudo apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev libffi-dev zlib1g-dev

sudo wget https://www.python.org/ftp/python/3.8.2/Python-3.8.2.tgz

sudo tar xzf Python-3.8.2.tgz

cd Python-3.8.2

sudo ./configure --enable-optimizations

sudo make altinstall

Step 4 – Check Python Version

python3 -V

sudo rm -f Python-3.8.2.tgz

sudo dpkg-reconfigure tzdata



sudo apt-get install -y python3-dev python3-pip libfreetype6-dev libjpeg-dev build-essential python3-rpi.gpio

sudo pip3.8 install --upgrade setuptools pip wheel

sudo pip3.8 install --upgrade socketIO-client luma.oled

sudo apt-get install python3-pycurl

git clone https://github.com/Maschine2501/Volumio-OledUI.git
 
chmod +x ~/Volumio-OledUI/oledui-nightly.py
 
sudo cp ~/Volumio-OledUI/oledui-nightly.service /lib/systemd/system/
 
sudo systemctl daemon-reload
 
sudo systemctl enable oledui-nightly.service

reboot



