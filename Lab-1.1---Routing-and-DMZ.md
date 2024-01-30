# syslog notes

* To allow syslog traffic we need to allowe UDP and TCP 514 ports for syslog traffic permanently 
 * `sudo firewall-cmd --permanent --add-port=514/tcp`
 * `sudo firewall-cmd --permanent --add-port=514/udp`
 * `sudo firewall-cmd --reload`

