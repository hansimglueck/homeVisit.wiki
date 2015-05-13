# Install a Raspi from scratch

_Incomplete docs... Please extend ;)_

## Install packages

    # apt-get install tmux mg supervisor (...)

## Checkout source code

    $ cd
    $ git clone git@github.com:hansimglueck/homeVisit.git

## Networking: DHCP/Nameserver/Router/NAT/Access Point

### Node number & hostname

Hostnames are constructed from node number: `homevisitpi1`, `homevisitpi2`, `homevisitpi3`, ...

In `/etc/hostname` (`N` node number):

    homevisitpiN

In `/etc/hosts`:

    [...]
    127.0.0.1       localhost homevisitpiN
    [...]

### dnsmasq

    # apt-get install dnsmasq

`/etc/dnsmasq.conf`:

    interface=wlan0
    no-dhcp-interface=eth0
    no-dhcp-interface=wlan1
    dhcp-range=interface:wlan0,10.0.0.100,10.0.0.199,infinite
    domain=visit.eu  
    local=/visit.eu/
    server=8.8.8.8
    server=8.8.4.4
    expand-hosts

`/etc/hosts`:

    10.0.0.1 home

### Routing

`/etc/sysctl.conf`:

    # Uncomment the next line to enable packet forwarding for IPv4
    net.ipv4.ip_forward=1

create NAT iptables rules:

    # iptables -t nat -A POSTROUTING -o wlan1 -j MASQUERADE
    # iptables -A FORWARD -i wlan1 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT
    # iptables -A FORWARD -i wlan0 -o wlan1 -j ACCEPT
    # sh -c "iptables-save > /etc/iptables.ipv4.nat"

`/etc/network/interfaces`:

    auto lo

    iface lo inet loopback

    allow-hotplug eth0
    iface eth0 inet dhcp

    allow-hotplug wlan0
    iface wlan0 inet static
    address 10.0.0.1
    netmask 255.255.255.0
    broadcast 10.0.0.255

    allow-hotplug wlan1
    iface wlan1 inet dhcp
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf

    up /sbin/iptables -F
    up /sbin/iptables -X
    up /sbin/iptables -t nat -F

    post-up ip route add 10.0.0.0/24 dev wlan0 src 10.0.0.1 table rt2
    post-up ip route add default via 10.0.0.1 dev wlan0 table rt2
    post-up ip rule add from 10.0.0.1/32 table rt2
    post-up ip rule add to 10.0.0.1/32 table rt2                                                                                                                   

    up sudo iptables-restore < /etc/iptables.ipv4.nat

    up service hostapd restart
    up service dnsmasq restart


In `/etc/iproute2/rt_tables` (unten eine zeile anfügen):

    1 rt2

Und:

    # apt-get install dnsutils

### hostapd (Access point)

    # apt-get install hostapd

`hostapd` is not compatible with our billo realtek wifi chipset. But these people know how it's done: http://www.daveconroy.com/turn-your-raspberry-pi-into-a-wifi-hotspot-with-edimax-nano-usb-ew-7811un-rtl8188cus-chipset/

    wget http://www.daveconroy.com/wp3/wp-content/uploads/2013/07/hostapd.zip
    unzip hostapd.zip 
    sudo mv /usr/sbin/hostapd /usr/sbin/hostapd.bak
    sudo mv hostapd /usr/sbin/hostapd.edimax 
    sudo ln -sf /usr/sbin/hostapd.edimax /usr/sbin/hostapd 
    sudo chown root.root /usr/sbin/hostapd 
    sudo chmod 755 /usr/sbin/hostapd

In `/etc/default/hostapd`:

    DAEMON_CONF="/etc/hostapd/hostapd.conf"

Create file `/etc/hostapd/hostapd.conf`:

    interface=wlan0
    driver=rtl871xdrv
    ssid=homevisit
    channel=6
    wmm_enabled=0    
    hw_mode=g
    ieee80211n=1  
    ht_capab=[HT40-][SHORT-GI-20][SHORT-GI-40][DSSS_CCK-40]
    wpa=2
    wpa_passphrase=XXXXXX
    wpa_key_mgmt=WPA-PSK
    wpa_pairwise=TKIP CCMP
    rsn_pairwise=CCMP
    macaddr_acl=0
    ctrl_interface=/var/run/hostapd
    max_num_sta=100
    auth_algs=1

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