We need remote access to the Raspi.

## Difficulties

* No fix internet connection
* Raspi is behind router and probably NAT
* Accessing the Raspi reliably from the Internet is pretty much impossible creating port forwardings

## Solution

The Raspi creates a tunneled port forwarding to its own SSH server through a remote server accessible from the internet.
AutoSSH does exactly this monitoring the connection and restarting it on demand.

1. The Raspi tries to establish a SSH tunnel to the remote server and its own SSH port is forwarded to a port on the remote server. Convention is to start at port `10000` and count up.
1. Once the tunnel is established, it is possible for an admin to connect to port `1000x` on the remote server to access the sshd on the raspi (and also further tunnel `80` to `localhost`).
