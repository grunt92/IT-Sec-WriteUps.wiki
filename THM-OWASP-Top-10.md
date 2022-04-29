# Introduction
## Read the above.
**No answer needed**

# Accessing machines
## Connect to our network or deploy the Attack Box
**No answer needed**

# [Severity 1] Injection
## I've understood Injection attacks.
**No answer needed**

# [Severity 1] OS Command Injection
## I've understood command injection. 
**No answer needed**

# [Severity 1]Command Injection Practical
## What strange text file is in the website root directory? 
Enter `ls` into the shell input.

**drpepper.txt**

## How many non-root/non-service/non-daemon users are there?
Enter `getent passwd` to get a list of all users.

**0**

## What user is this app running as?
Enter `whoami`

**www-data**

## What is the user's shell set as?
Enter `getent passwd | grep www-data` the value after the last ":" is the answer
**/usr/sbin/nologin**

## What version of Ubuntu is running?
Enter `lsb_release -a`
**18.0.4**

## Print out the MOTD.  What favorite beverage is shown?
Use `ls /etc | grep motd` to get the directories associated with motd. Then use `ls /etc/update-motd.d` to get all files within the directory. Use `cat /etc/update-motd.d/header00` and search for the answer at the end of the file.

**DR PEPPER**

# [Severity 2] Broken Authentication
## I've understood broken authentication mechanisms.
**No answer needed**

# [Severity 2] Broken Authentication Practical 
## What is the flag that you found in darren's account? 
Click on "Register" and register as " darren"(with a space in front of the name). Then login with the registered credentials and get the flag.

**fe86079416a21a3c99937fea8874b667**

## Now try to do the same trick and see if you can login as arthur.
**No answer needed**

## What is the flag that you found in arthur's account?
Click on "Register" and register as " arthur"(with a space in front of the name). Then login with the registered credentials and get the flag.

**d9ac0f7db4fda460ac3edeb75d75e16e**

# [Severity 3] Sensitive Data Exposure (Introduction)
## Read the introduction to Sensitive Data Exposure and deploy the machine.
**No answer needed**

# [Severity 3] Sensitive Data Exposure (Supporting Material 1) 
## Read and understand the supporting material on SQLite Databases. 
**No answer needed**

# [Severity 3] Sensitive Data Exposure (Supporting Material 2) 
## Read the supporting material about cracking hashes. 
**No answer needed**

# [Severity 3] Sensitive Data Exposure (Challenge)
## What is the name of the mentioned directory? 
Use `gobuster dir --url IP -w /usr/share/wordlists/dirbuster/directory-list-2.3-small.txt` in your terminal.

**/assets**

## Navigate to the directory you found in question one. What file stands out as being likely to contain sensitive data?
Navigate to "IP/assets":

**webapp.db**

## Use the supporting material to access the sensitive data. What is the password hash of the admin user?
Use `wget IP/assets/webapp.db` to download the database and open it using `sqlite3 webapp.db`. Enter `.tables` to get a list of all tables. You will see that there is a table called "users". Use `SELECT * FROM users` to get the answer. The hash is the value after the user name:

**6eea9b7ef19179a06954edd0f6c05ceb**

## Crack the hash.<br/>What is the admin's plaintext password?
Copy the hash and use "crackstation.net" to crack the hash.

**qwertyuiop**

## Login as the admin. What is the flag?
**THM{Yzc2YjdkMjE5N2VjMzNhOTE3NjdiMjdl}**



