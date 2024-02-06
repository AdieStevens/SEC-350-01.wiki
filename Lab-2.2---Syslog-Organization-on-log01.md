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
    * go into your file where 
     