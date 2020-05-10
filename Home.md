* Create a new repo and push it to GitHub
if you are using ssh-keys, don't forget:
* Set keys which will be using to establish GitHub connection:
    
    * Linux: /home/%username%/.ssh/config 
    * MacOS: /Users/%username%/.ssh/config

<br>  `Hostname %example.com%/IP-address`
<br>  `IdentityFile /home/%username%/.ssh/public_keyfile`
  
* Restart ssh-service

<b>AND</b>:

1. go to local folder and do "git init"
2. git remote add origin (with your repo url) // simply copy from your repo
3. git add -A
4. git commit -m "your commit"
5. git push -u origin master
