    sudo apt-get install python-smbus
    sudo apt-get install i2c-tools

Open:

    sudo nano /etc/modules

Add two lines:

    i2c-bcm2708 
    i2c-dev

If existing open:

    sudo nano /etc/modprobe.d/raspi-blacklist.conf

Comment out:

    blacklist spi-bcm2708
    blacklist i2c-bcm2708

Open:

    sudo nano /boot/config.txt 

Add two lines:

    dtparam=i2c1=on
    dtparam=i2c_arm=on

Reboot.

Test and get the I2C address:

    sudo i2cdetect -y 1

Install Adafruit libraries:

    git clone https://github.com/adafruit/Adafruit-Raspberry-Pi-Python-Code.git

Test the LED toy by calling the test programs:

    cd Adafruit-Raspberry-Pi-Python-Code
    cd Adafruit_LEDBackpack 

    sudo python ex_8x8_pixels.py
    sudo python ex_7segment_clock.py
    sudo python ex_bargraph.py

Class Doku:
https://learn.adafruit.com/matrix-7-segment-led-backpack-with-the-raspberry-pi/class-summary


