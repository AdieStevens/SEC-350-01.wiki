# syslog notes

* To allow log01 syslog traffic we need to allowe UDP and TCP 514 ports for syslog traffic permanently 
    * `sudo firewall-cmd --permanent --add-port=514/tcp`
    * `sudo firewall-cmd --permanent --add-port=514/udp`
    * `sudo firewall-cmd --reload`
* Now we need to be able to recieve these syslog messages through these ports on log01 and we can find that in 
   * `nano /etc/rsyslog.conf`
   * go down to where it talks about udp and tcp 514 and uncomment those lines out
   * Check if this worked by typing 
        * `netstat -tupan | grep 514`

* Make sure rsyslog is installed and running on where you want to communicate through in this case our web01 box
   * `yum install rsyslog`
   * `sudo systemctl enable rsyslog`
   * `sudo systemctl start rsyslog`
   * `sudo systemctl status rsyslog`
* Create file on web01 to communicate with log01 (172.16.50.5)
   * `nano /etc/rsyslog.d/sec350.conf`
* In the file write  
    * `user.noteice @172.16.50.5`(log01 address) 
* Test rsyslog messaging from web01 to log01, on web 01 use local logger utility to send a syslog message 
   * `sudo systemctl restart rsyslog`
   * `logger -t test TESTFROMWEB01TOLOG01`
* Now on log01
   * `sudo tail /var/log/messages`
   *  You should see your message in there if not try restarting rsyslog on both machines and check your network configurations on both boxes
   
    