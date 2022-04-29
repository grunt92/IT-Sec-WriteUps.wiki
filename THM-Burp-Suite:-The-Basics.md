# Introduction
## Deploy the machine attached to the task by pressing the green "Start Machine" button, as well as the AttackBox (using the "Start AttackBox" button at the top of the page) if you are not using your own machine. 
**No answer needed**

# Getting Started What is Burp Suite?
##  Which edition of Burp Suite will we be using in this module?
**Burp Suite Community**

## Which edition of Burp Suite runs on a server and provides constant scanning for target web apps?
**Burp Suite Enterprise**

## Burp Suite is frequently used when attacking web applications and ______ applications.
**mobile**

# Getting Started Features of Burp Community
## Which Burp Suite feature allows us to intercept requests between ourselves and the target?
**Proxy**

## Which Burp tool would we use if we wanted to bruteforce a login form?
**Intruder**

# Getting Started Installation
## If you have chosen not to use the AttackBox, make sure that you have a copy of Burp Suite installed before proceeding.
**No answer needed**

# Getting Started The Dashboard
## Open Burp Suite and have a look around the dashboard. Make sure that you are comfortable with it before moving on.
**No answer needed**

# Getting Started Navigation
## Get comfortable navigating around the top menu bars.
**No answer needed**

# Getting Started Options
## Change the Burp Suite theme to dark mode
**No answer needed**

## In which Project options sub-tab can you find reference to a "Cookie jar"?
**Sessions**

## In which User options sub-tab can you change the Burp Suite update behaviour?
**Misc**

## What is the name of the section within the User options "Misc" sub-tab which allows you to change the Burp Suite keybindings?
**Hotkeys**

## If we have uploaded Client-Side TLS certificates in the User options tab, can we override these on a per-project basis (Aye/Nay)?
**Aye**

## There are many more configuration options available. Take the time to read through them.<br/>In the next section, we will cover the Burp Proxy -- a much more hands-on aspect of the room.
**No answer needed**

# Proxy Introduction to the Burp Proxy
## Which button would we choose to send an intercepted request to the target in Burp Proxy?
**Forward**

## [Research] What is the default keybind for this?<br/>Note: Assume you are using Windows or Linux (i.e. swap Cmd for Ctrl). 
**Ctrl+F**

# Proxy Connecting through the Proxy (FoxyProxy)
## Read through the options in the right-click menu.<br/>There is one particularly useful option that allows you to intercept and modify the response to your request.<br/>What is this option?<br/>Note: The option is in a dropdown sub-menu.
**No answer needed**

## [Bonus Question -- Optional] Try installing FoxyProxy standard and have a look at the pattern matching features.
**No answer needed**

# Proxy Proxying HTTPS
## If you are not using the AttackBox, configure Firefox (or your browser of choice) to accept the Portswigger CA certificate for TLS communication through the Burp Proxy.
**No answer needed**

# Proxy The Burp Suite Browser
## Using the in-built browser, make a request to `http://MACHINE_IP/` and capture it in the proxy.
**No answer needed**

# Proxy Scoping and Targeting
## Add `http://MACHINE_IP/` to your scope and change the Proxy settings to only intercept traffic to in-scope targets.<br/>See the difference between the amount of traffic getting caught by the proxy before and after limiting the scope.
**No answer needed**

# Proxy Site Map and Issue Definitions
## Take a look around the site on `http://MACHINE_IP/` -- we will be using this a lot throughout the module. Visit every page linked to from the homepage, then check your sitemap -- one endpoint should stand out as being very unusual!<br/>Visit this in your browser (or use the "Response" section of the site map entry for that endpoint)<br/>What is the flag you receive?
The unusual site is "5yjR2GLcoGoij2ZK". Visit the site and you will get the flag:

**THM{NmNlZTliNGE1MWU1ZTQzMzgzNmFiNWVk}**

## Look through the Issue Definitions list.<br/>What is the typical severity of a Vulnerable JavaScript dependency?
**low**

# Practical Example Attack
## Try typing: `<script>alert("Succ3ssful XSS")</script>`, into the "Contact Email" field. You should find that there is a client-side filter in place which prevents you from adding any special characters that aren't allowed in email addresses:
**No answer needed**

## Fortunately for us, client-side filters are absurdly easy to bypass. There are a variety of ways we could disable the script or just prevent it from loading in the first place.<br/>Let's focus on simply bypassing the filter for now.<br/>First, make sure that your Burp Proxy is active and that the intercept is on.

**No answer needed**

## Now, enter some legitimate data into the support form. For example: "pentester@example.thm" as an email address, and "Test Attack" as a query.<br/>Submit the form -- the request should be intercepted by the proxy.
**No answer needed**

## With the request captured in the proxy, we can now change the email field to be our very simple payload from above: <script>alert("Succ3ssful XSS")</script>. After pasting in the payload, we need to select it, then URL encode it with the Ctrl + U shortcut to make it safe to send.
**No answer needed**

## Finally, press the "Forward" button to send the request.<br/>You should find that you get an alert box from the site indicating a successful XSS attack!
**No answer needed**

## Congratulations, you bypassed the filter!<br/>Don't expect it to be quite so easy in real life, but this should hopefully give you an idea of the kind of situation in which Burp Proxy can be useful.
**No answer needed**

# Conclusion Room Conclusion
## I understand the fundamentals of using Burp Suite!
**No answer needed**







