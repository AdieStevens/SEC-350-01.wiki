# Netplan Configuration

**Hostname**

`sudo nano /etc/hostname`
`jump-adie` or whatever you want to call it

**Netplan**

     /etc/netplan/00-installer-config.yaml

      network:
        renderer: networkd
        version: 2
        ethernets:
          ens160:
            addresses:
              - 172.16.50.4/29
            routes:
              - to: default
                via: 172.16.50.2
            nameservers:
              addresses: [172.16.50.4, 8.8.8.8]