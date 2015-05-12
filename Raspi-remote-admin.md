We need remote access to the Raspi.

## Difficulties

* No fix internet connection
* Raspi is behind router and probably NAT
* Accessing the Raspi reliably from the Internet is pretty much impossible using port forwardings

## Solution

The Raspi creates a tunneled port forwarding to its own SSH server through a remote server accessible from the internet.
AutoSSH does exactly this monitoring the connection and restarting it on demand.

1. The Raspi tries to establish a SSH tunnel to the remote server and its own SSH port is forwarded to a port on the remote server. Remote ports are calculated based on raspi hostname: `homevisipi1` uses `10000`, `homevisitpi2` uses `10001` and so on...
1. Once the tunnel is established, it is possible for an admin to connect to port `1000x` on the remote server to access the sshd on the raspi (and furthermore tunnel raspi port `80` to local machine).

## How-to

### On the raspi

Make sure autossh is installed on the raspi:

    # apt-get install autossh

Create file: `/home/pi/homeVisit/DIZZICONF`:

    export DIZZIPORT=10000
    export DIZZIHOST=USERNAME@REMOTEHOST

Create cron jobs for user `pi`:

    $ crontab -e

Add the following line and save:

    @reboot /home/pi/homeVisit/shellscripts/tunnel.sh

Reboot the Raspi.

### To access the raspi

Shell login:

    $ ssh -p10001 pi@REMOTEHOST

Shell login and forwarding raspi port `80` to local port `8080`:

    $ ssh -p10001 -L 8080:localhost:80 pi@REMOTEHOST

You should now be able to open a browser page on `http://localhost:8080/admin`.
