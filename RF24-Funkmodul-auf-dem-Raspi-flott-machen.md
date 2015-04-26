(Anleitung: http://et92.de/2014/08/kommunikation-von-arduino-zu-raspberry-pi-via-nrf24l01-und-rf24-library/)

---------------------------------------
SPI-Modul aktivieren
---------------------------------------

In /boot/config.txt anfügen:

    dtparam=spi=on

REBOOT!

siehe: http://www.raspberrypi.org/forums/viewtopic.php?f=28&t=105360&p=727886

Dann:

    sudo modprobe spi-bcm2708

Check:

    cd /dev
    ls

—> spidev0.0 und spidev0.1 müssen mit gelistet sein
 

Evtl. in /etc/modules

    spi-bcm2708

mit einfügen, damit SPI-Modul immer geladen wird (vielleicht nicht nötig).



---------------------------------------
RF24-Library mit pyWrapper installieren
---------------------------------------

Siehe:
https://tmrh20.github.io/RF24/RPi.html
https://tmrh20.github.io/RF24/Python.html

Automated Install:

Download the install.sh file from http://tmrh20.github.io/RF24Installer/RPi/install.sh:

    wget http://tmrh20.github.io/RF24Installer/RPi/install.sh

Make it executable:

    chmod +x install.sh

Run it and choose your options

    ./install.sh


Wenn man Beispiele ausprobieren will:

Run an example from one of the libraries

    cd rf24libs/RF24/examples_RPi
    make
    sudo ./gettingstarted

Einige Anpassungen in gettingstarted.cpp gemacht:

    RF24 radio(RPI_V2_GPIO_P1_22, BCM2835_SPI_CS0, BCM2835_SPI_SPEED_8MHZ);
    const uint64_t pipes[2] = { 0xF0F0F0F0E1LL, 0xF0F0F0F0D2LL };

Dann:

    make
    sudo ./gettingstarted

„0“ für Receiver

„1“ für Transmitter

-------------------------
Install the boost libraries: (Note: Only the python libraries should be needed, this is just for simplicity)
-------------------------

    sudo apt-get install libboost1.50-all
 
    cd RF24/RPi/pyRF24

Build the library:

    ./setup.py build

Install the library

    sudo ./setup.py install


Wenn man Beispiele ausprobieren will:

Dann in RF24/examples_RPi pingpair_dyn.py Konfigurationen anpassen:

    radio = RF24(RPI_V2_GPIO_P1_15, BCM2835_SPI_CS0, BCM2835_SPI_SPEED_8MHZ)

oder (je nach Verschaltung)

    radio = RF24(RPI_V2_GPIO_P1_22, BCM2835_SPI_CS0, BCM2835_SPI_SPEED_8MHZ)

(Aufs Arduino passendes pingpair_dyn.ino laden, ggf. anpassen: RF24 radio(9,10);)

Auf dem Raspi starten:

    sudo ./pingpair_dyn.py
 
 
ein python-Skript ausführbar machen:

    chmod +x myscript.py



(Das Radiomodul funktioniert am Raspi nur mit Kondensator einwandfrei (100uF). Am Arduino umso besser (10uF).
siehe: http://hack.lenotta.com/arduino-raspberry-pi-switching-light-with-nrf24l01/)