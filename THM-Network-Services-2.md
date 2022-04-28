# Get Connected
## Ready? Let's get going!
**No answer needed**

# Understanding NFS
## What does NFS stand for?
**Network File System**

## What process allows an NFS client to interact with a remote directory as though it was a physical device?
**Mounting**

## What does NFS use to represent files and directories on the server?
**file handle**

## What protocol does NFS use to communicate between the server and client?
**RPC**

## What two pieces of user data does the NFS server take as parameters for controlling user permissions? Format: parameter 1 / parameter 2
**user id / group id**

## Can a Windows NFS server share files with a Linux client? (Y/N)
**Y**

## Can a Linux NFS server share files with a MacOS client? (Y/N)
**Y**

## What is the latest version of NFS? [released in 2016, but is still up to date as of 2020] This will require external research.
**4.2**

# Enumerating NFS
## Conduct a thorough port scan scan of your choosing, how many ports are open?
Run `nmap -p- -A IP`

**7**

## Which port contains the service we're looking to enumerate?
**2049**

## Now, use /usr/sbin/showmount -e [IP] to list the NFS shares, what is the name of the visible share?
**/home**

## Time to mount the share to our local machine!<br/>First, use "mkdir /tmp/mount" to create a directory on your machine to mount the share to. This is in the /tmp directory- so be aware that it will be removed on restart.<br/>Then, use the mount command we broke down earlier to mount the NFS share to your local machine. Change directory to where you mounted the share- what is the name of the folder inside?
Run `sudo mount -t nfs IP:home /tmp/mount -nolock`. Use `cd /tmp/mount` than run `ls`.

**cappucino**

## Have a look inside this directory, look at the files. Looks like  we're inside a user's home directory...

## Interesting! Let's do a bit of research now, have a look through the folders. Which of these folders could contain keys that would give us remote access to the server?
**.ssh**

## Which of these keys is most useful to us?
**id_rsa**

## Copy this file to a different location your local machine, and change the permissions to "600" using "chmod 600 [file]".<br/>Assuming we were right about what type of directory this is, we can pretty easily work out the name of the user this key corresponds to.<br/>Can we log into the machine using ssh -i <key-file> <username>@<ip> ? (Y/N)
**Y**

# Exploiting NFS
## First, change directory to the mount point on your machine, where the NFS share should still be mounted, and then into the user's home directory.
**No answer needed**

## Download the bash executable to your Downloads directory. Then use "cp ~/Downloads/bash ." to copy the bash executable to the NFS share. The copied bash shell must be owned by a root user, you can set this using "sudo chown root bash"
**No answer needed**

## Now, we're going to add the SUID bit permission to the bash executable we just copied to the share using "sudo chmod +[permission] bash". What letter do we use to set the SUID bit set using chmod?
**s**
_Note: After setting the permission suid permission you may also have to set the executable permission using `chmod +x bash`_

##  Let's do a sanity check, let's check the permissions of the "bash" executable using "ls -la bash". What does the permission set look like? Make sure that it ends with -sr-x.
**-rwsr-sr-x**

## Now, SSH into the machine as the user. List the directory to make sure the bash executable is there. Now, the moment of truth. Lets run it with "./bash -p". The -p persists the permissions, so that it can run as root with SUID- as otherwise bash will sometimes drop the permissions.
**No answer needed**

## Great! If all's gone well you should have a shell as root! What's the root flag?
Follow the instructions of the previous task. Eventually the bash-script will not work as intended. If the script does not execute properly you can run `sudo ./bash -p`. If this still does not work you can also change the permissions using `chmod 777 bash`.
**THM{nfs_got_pwned}**

# Understanding SMTP
## What does SMTP stand for?
**Simple Mail Transfer Protocol**

## What does SMTP handle the sending of? (answer in plural)
**emails**

## What is the first step in the SMTP process?
**SMTP handshake**

## What is the default SMTP port?
**25**

## Where does the SMTP server send the email if the recipient's server is not available?
**smtp queue**

## On what server does the Email ultimately end up on?
**POP/IMAP**

## Can a Linux machine run an SMTP server? (Y/N)
**Y**

## Can a Windows machine run an SMTP server? (Y/N)
**Y**

# Enumerating SMTP
## First, lets run a port scan against the target machine, same as last time. What port is SMTP running on?




