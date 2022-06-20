# Deploy the vulnerable Windows machine
## Deploy the machine and access its web server 
**No answer needed**

## Whats the name of the clown displayed on the homepage
**Pennywise**

# Using Hydra to brute-force a login
## What request type is the Windows website login form using?
Use the Network-Tab of the Developer-Tools on your device, go to the login page and try to login to the site. In the network-tab you find the attempted login including the request type.

**POST**

## Guess a username, choose a password wordlist and gain credentials to a user account!
Use the Network-Tab of the Developert-Tools again. Send a request and copy the request in its raw-form. Exchange the username for "admin" and the password with "^PASS^". Now run `hydra -t 64 -l admin -P /Path/to/wordlists IP http-post-form "/Account/login.aspx?ReturnURL=/admin/:Request:Login failed"` and you get the password.

**1qaz2wsx**

## Below is a mini cheatsheet
**No answer needed**

# Compromise the machine
## Now you have logged into the website, are you able to identify the version of the BlogEngine?
Navigate to "IP/admin/about.cshtml" and you get the answer.

**3.3.6.0**

## What is the CVE?
Go to https://www.exploit-db.com/ and search for "BlogEngine". Select the exploit with the correct version and marked as verified.

**CVE-2019-6714**

## Using the public exploit, gain initial access to the server.<br/>Who is the webserver running as?
Download the found exploit and follow the given instructions. After the reverse-shell is established you can run `whoami` to get the desired information.

**iis apppool\blog**

# Windows Privilege Escalation
## If you don't know how to do this, I suggest completing the Metasploit room first!

**No answer needed**

## 
