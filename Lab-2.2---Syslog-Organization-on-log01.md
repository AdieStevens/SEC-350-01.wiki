# Important Overview of Lab 

* How to change password of vyos 
  * `Set system login user vyos authentication plaintext-password NEW_PASSWORD`
  *  of course before you have to do configure then after commit and save 

* ssh keybased authentication 
  * ssh into log01 from mgmt01 
  * first create ssh-key on your mgmt01 
       * `ssh-keygen -t rsa`
  * Once generated you can then copy that id to our log01 IP to then ssh into it  
       * `ssh-copy-id user@x.x.x.x `
  * now you can ssh 
       * `ssh user@x.x.x.x`
* How to log authpriv messages on linux systems 
    * go into your file where you communicate with your log01 
    * `sudo nano /etc/rsyslog.d/sec350.conf`
    * then add 
       * `authpriv.* @x.x.x.x` (log01 ip address in the x's) 
* rsyslog documentation covering the new drop in file configuration on the server as well as the changes to the web 01 client to forward authentication events. 
   * we wget a custome rsyslog drop in file to do this we did 
   * Yum install wget if you have not already 
       * `Cd /etc/rsylog.d`
       * `Wget http://path/to/file.conf`
       * `Wget https://raw/.githubusercontent.com/gmcyber/sec-350-share/main/03-sec250.conf`
           * Send web 01 message that we have done through previous labs to test it 
           * `Logger -t SEC350 blah blah blah` 
           * `Cat /var/log/remote-syslog/web01-adie/2024.02.06.SEC350.log` ( check date )  
           * If any problems try 
           * `Sudo systemctl restart rsyslog`
       * only changes we made to the web01 was when I went over the log authpriv messages 

* How to forward authentication events from vyos to a remote syslog server 
    * `Set system syslog host 172.16.50.5 facility authpriv level info`
    * `commit`
    * `save`   

# Troubleshooting 

* Make sure to set nat source rule to your wan interface for me that was eth0 
* make sure to set up DNS forwarding for LAN 
* Check to make sure your VMware is on the right network adapter
* Reboot vyos everytime you try something new 
* Make sure you have packages 
    * yum install tree,wget or whatever package you are trying to use
* check syntax but really that was it not too much trouble this lab 