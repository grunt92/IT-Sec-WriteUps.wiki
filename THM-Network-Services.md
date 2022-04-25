# Get Connected
## Ready? Let's get going!
**No answer needed**

# Understanding SMB
## What does SMB stand for?
**Server Message Block**

## What type of protocol is SMB?
**response-request**

## What do clients connect to servers using?
**TCP/IP**

## What systems does Samba run on?
**Unix**

# Enumerating SMB
## Conduct an nmap scan of your choosing, How many ports are open?
Run `sudo nmap -sS -Pn -p- IP`on the terminal.
**3**

## What ports is SMB running on?
139/445

## Let's get started with Enum4Linux, conduct a full basic enumeration. For starters, what is the workgroup name?
Run `enum4linux IP` on your terminal.
**WORKGROUP**

## What comes up as the name of the machine?
**POLOSMB**

## What operating system version is running?
**6.1**

## What share sticks out as something we might want to investigate?
**profiles**

# Exploiting SMB
## What would be the correct syntax to access an SMB share called "secret" as user "suit" on a machine with the IP 10.10.10.2 on the default port?
**smbclient //10.10.10.2/secret -U suit -p 445**

## Great! Now you've got a hang of the syntax, let's have a go at trying to exploit this vulnerability. You have a list of users, the name of the share (smb) and a suspected vulnerability. 
**No answer needed**

## Lets see if our interesting share has been configured to allow anonymous access, I.E it doesn't require authentication to view the files. We can do this easily by:<br/>- using the username "Anonymous"<br/>- connecting to the share we found during the enumeration stage<br/> - and not supplying a password.<br/>Does the share allow anonymous access? Y/N?
Run `smbclient //IP/profiles -U Anonymous -p 445` on your terminal. 
**Y**

## Great! Have a look around for any interesting documents that could contain valuable information. Who can we assume this profile folder belongs to? 
Use `more ""Working From Home Information.txt"` to get the content of the file.
**John Cactus**

## What service has been configured to allow him to work from home
**ssh**

## Okay! Now we know this, what directory on the share should we look in?
**.ssh**

## This directory contains authentication keys that allow a user to authenticate themselves on, and then access, a server. Which of these keys is most useful to us?
**id_rsa**

## Download this file to your local machine, and change the permissions to "600" using "chmod 600 [file]".<br/>Now, use the information you have already gathered to work out the username of the account. Then, use the service and key to log-in to the server.<br/>What is the smb.txt flag?
Change the directory using `cd .ssh`. Download the "id_rsa"-file using `get`. Exit smb-client or open a second terminal and navigate to the directory to which you downloaded the file. Run `chmod 600 id_rsa` and `ssh -i id_rsa cactus@IP`. Open "smb.txt" using `cat smb.txt`.

**THM{smb_is_fun_eh?}

# Understanding Telnet
## What is Telnet?
**application protocol**

## What has slowly replaced Telnet?
**ssh**

## How would you connect to a Telnet server with the IP 10.10.10.3 on port 23?
**telnet 10.10.10.3 23**

## The lack of what, means that all Telnet communication is in plaintext?
**encryption**

# Enumerating Telnet
## How many ports are open on the target machine?  
Run `sudo nmap -sS -Pn -p- IP`.
**1**

## What port is this?
**8012**

## This port is unassigned, but still lists the protocol it's using, what protocol is this?
**tcp**

## Now re-run the nmap scan, without the -p- tag, how many ports show up as open?
Run `sudo nmap -sS -Pn IP`.
**0**

## Here, we see that by assigning telnet to a non-standard port, it is not part of the common ports list, or top 1000 ports, that nmap scans. It's important to try every angle when enumerating, as the information you gather here will inform your exploitation stage.
**No answer needed**

## Based on the title returned to us, what do we think this port could be used for?
Run `telnet IP 8012`on your telnet.

**a backdoor**

## Who could it belong to? Gathering possible usernames is an important step in enumeration.
Run `sudo nmap -A -p 8012 IP` on the terminal.
**Skidy**

## Always keep a note of information you find during your enumeration stage, so you can refer back to it when you move on to try exploits.
**No answer needed**

# Exploiting Telnet
## Okay, let's try and connect to this telnet port! If you get stuck, have a look at the syntax for connecting outlined above.
**No answer needed**

## Great! It's an open telnet connection! What welcome message do we receive?
Run `telnet IP 8012` to get access to the backdor.
**SKIDY'S BACKDOOR**

## Let's try executing some commands, do we get return on any input we enter into the telnet session? (Y/N)
**N**

## Hmm... that's strange. Let's check to see if what we're typing is being executed as a system command.
**No answer needed**

## Start a tcpdump listener on your local machine. This starts a tcpdump listener, specifically listening for ICMP traffic, which pings operate on.
**No answer needed**

## Now, use the command "ping [local THM ip] -c 1" through the telnet session to see if we're able to execute system commands. Do we receive any pings? Note, you need to preface this with .RUN (Y/N)
**Y**









