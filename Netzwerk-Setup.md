# MTU-size

mit folgendem schönen Befehl die tatsächliche MTU-size des vorliegenden WLANs finden:

    ping -c 1 -s $((1500-28)) -M do www.debian.org

und dann in /etc/network/interfaces setzen mit:

    iface wlan1 ....
      pre-up /sbin/ifconfig wlan1 mtu 1492

