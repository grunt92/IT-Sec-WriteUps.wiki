# Introduction
## Deploy the machine.<br/>Who is the employee of the month?
Inspect the image found on the website and you will see that the image is called "BillHarper.png".

**Bill Harper**

# Initial Access
## Scan the machine with nmap. What is the other port running a web server on?
**8080**

## Take a look at the other web server. What file server is running?
Copy the description of the file server ("HttpFileServer httpd 2.3") and search for it using a search engine. You should find the name for this server.

**Rejetto Http File Server**

## What is the CVE number to exploit this file server?
Use exploit-db to search for "rejetto" and look for a vulnerability using metasploit.
**2014-6287**

## 
