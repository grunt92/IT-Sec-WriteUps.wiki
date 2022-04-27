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




