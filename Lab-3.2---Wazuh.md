# Installation: 

* First I ssh into my wazuh server that way I could copy and paste random generated passwords
* Then we want to install a single node on wazuh 
   * `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash`
* Then we need to change the ownership 
   * `Chmod +x wazuh-install.sh`
* From there it will take awhile for it to run 
* Then it will tell you how to access your wazuh dashboard along with a username and random generated password 

# Setting up Wazuh/OSSEC Agent on Web01 
* Find the groups screen in Wazuh, create a new group called linux
* Find the agents screen in Wazuh, Deploy a new agent with the following configuration.
  * Redhat/CentoS
  * CentOS 6 or higher (Note, it will work on rocky 8)
  * x86_64
  * 172.16.200.10
  * Linux
* his will give you the syntax for a command that you can run on Web01 to install the agent

* Run the command on your web01 server
* Use the systemctl commands provided by Wazuh to Start the Wazuh agent on web01

#  Wazuh 

* Now that you are in we tried doing failed ssh attempts into our web01 
* Wazuh picked up these failed attempts under security events and gives us information on when and who was trying to access our system 

# Configuration Files

* Wazuh agent configuration location: 
  * `/var/ossec/etc/shared/agent.conf`
* Wazuh Default locations 
  * `/var/ossec`
* Wazuh main config file
  * `/var/ossec/etc/shared/agent.conf`
