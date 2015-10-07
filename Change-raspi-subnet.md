# Change the raspi subnet??

New subnet: `10.42.187.0`

## Change the following files on the raspi

/etc/dnsmasq.conf

    dhcp-range=wlan0,10.42.187.100,10.42.187.199,12h

/etc/hosts

    10.42.187.1	home

/etc/network/interfaces

    address 10.42.187.1
    ...
    post-up ip route add 10.42.187.0/24 dev wlan0 src 10.42.187.1 table rt2
    post-up ip route add default via 10.42.187.1 dev wlan0 table rt2
    post-up ip rule add from 10.42.187.1/32 table rt2
    post-up ip rule add to 10.42.187.1/32 table rt2

## Change the IP address of the APs

Login in the admin of the AP, change the AP Ip address to `10.42.187.2`.
(Try admin/admin or admin/password)

## In the code change

game/setupMonitoring.js

    ping.sys.probe('10.42.187.2', function (isAlive) {
