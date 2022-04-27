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

