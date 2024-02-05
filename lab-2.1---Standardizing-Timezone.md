# Time Settings for Linux Systems 

*  Go to your /etc/rsyslog.conf on whatever linux system you are on 
* Then find a line that has "TraditionalFileFormat" in it and comment out that line 
* For example in CentOS it will say 
   * "$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
   * You want to comment that out by typing # before the line 
* After you are done with that make sure you restart rsyslog
   * `sudo systemctl restart rsyslog`