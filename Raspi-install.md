# Install a Raspi from scratch

_Incomplete docs... Please extend ;)_

## Install packages

    # apt-get install tmux mg supervisor (...)

## Checkout source code

    $ cd
    $ git clone git@github.com:hansimglueck/homeVisit.git

## Wifi AP

http://www.maketecheasier.com/set-up-raspberry-pi-as-wireless-access-point/

## DHCP

...

## Nameserver

...

## MongoDB

http://www.widriksson.com/install-mongodb-raspberrypi/

bei problemen mit der datenbank wegen sd-card hart raus:
http://docs.mongodb.org/manual/tutorial/recover-data-following-unexpected-shutdown/

in kurz:

    # sudo /etc/init.d/mongod stop
    # sudo mongod --dbpath /var/lib/mongodb/ --repair
    # sudo chown -R mongodb:nogroup /var/lib/mongodb/
    # sudo /etc/init.d/mongod start
    # sudo /etc/init.d/homevisit restart

## supervisord

supervisord starts the following processes at boot time:

* homeVisit node.js server
* hardware scripts (button_client and alike)

Furthermore it monitors services and restarts them in case they crash or are killed.

### Configure

A configure file comes with homeVisit

    # cd /etc/supervisor/conf.d
    # ln -s /home/pi/homeVisit/homevisit-supervisord.conf homevisit.conf

Needs log-directory:

    # mkdir /home/pi/homeVisit/logs

Have a look [[here|supervisord]] on how to use supervisord.