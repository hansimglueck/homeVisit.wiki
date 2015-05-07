# Install a Raspi from scratch

_Incomplete docs... Please extend ;)_

## Install packages

    # apt-get install tmux mg supervisor (...)

## Checkout source code

    $ cd
    $ git clone git@github.com:hansimglueck/homeVisit.git

## Wifi AP

http://www.maketecheasier.com/set-up-raspberry-pi-as-wireless-access-point/

## DHCP/Nameserver/Router

    apt-get install dnsmasq
    /etc/dnsmasq.conf:
    local=/visit.eu/
    expand-hosts
    domain=visit.eu
    dhcp-range=wlan0,10.0.0.100,10.0.0.199,12h
    interface=wlan0


    /etc/hosts:
    10.0.0.1 home

    Routing:
    sudo nano /etc/sysctl.conf
    # Uncomment the next line to enable packet forwarding for IPv4
    net.ipv4.ip_forward=1

    sudo iptables -t nat -A POSTROUTING -o wlan1 -j MASQUERADE
    sudo iptables -A FORWARD -i wlan1 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT
    sudo iptables -A FORWARD -i wlan0 -o wlan1 -j ACCEPT
    sudo sh -c "iptables-save > /etc/iptables.ipv4.nat"
    in /etc/network/interfaces:
    up iptables-restore < /etc/iptables.ipv4.nat

    sudo nano /etc/iproute2/rt_tables
    unten eine zeile anfügen:
    1 rt2

    sudo ip route add 10.0.0.0/24 dev wlan0 src 10.0.0.1 table rt2
    sudo ip route add default via 10.0.0.1 dev wlan0 table rt2
    sudo ip rule add from 10.0.0.1/32 table rt2
    sudo ip rule add to 10.0.0.1/32 table rt2

    sudo apt-get install dnsutils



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