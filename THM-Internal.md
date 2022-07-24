# Pre-engagement Briefing
## I understand the scope of work
**No answer needed**

# Deploy and Engage the Client Environment
## User.txt Flag
Use `nmap -A -p- IP` to gather information of all open ports. Only http and ssh ports are available. For the http-port we run `gobuster dir --url http://IP -w /Path/to/wordlist` to check the directories. You will find a blog that is written using Wordpress. To scan this blog you can use `wpscan --url IP/blog` to check for possible users of the blog. You will get the information that there is one user called "admin". To brute-force the admin-user run `wpscan --url IP/blog -U admin -P /Path/to/wordlist` and you'll get the password. The blog does not seem to function correctly but by adding the IP to "/etc/hosts". By visiting the login you can use the credentials to gain access to the admin dashboard.
In the dashboard navigate to the Theme-Editor and edit the 404.php-template to include a php-reverse-shell. Establish a more stable shell by running `python -c 'import pty; pty.spawn("/bin/bash")'`. In the "/opt"-directory you can find a file called "wp-save.txt" run `cat /opt/wp-save.txt` and you will get the info regarding the credentials for the user "aubreanna". Run `su aubreanna` and enter the password and you get access to aubreannas account. Run `cat /home/aubreanna/user.txt` to gain the flag.

## Root.txt Flag

