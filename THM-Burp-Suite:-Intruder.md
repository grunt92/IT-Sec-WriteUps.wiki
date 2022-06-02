# Introduction Room Outline
## Deploy the machine!<br/> You should also deploy the AttackBox (using the "Start AttackBox" button at the top of the page) if you are not using your own attack VM.
**No answer needed**

# Intruder What is Intruder?
## Which section of the Options sub-tab allows you to control what information will be captured in the Intruder results?
**Attack Results**

## In which Intruder sub-tab can we define the "Attack type" for our planned attack?
**Positions**

# Intruder Positions
## Have a play around with the positions selector. Make sure that you are comfortable with the processes of adding, clearing, and automatically selecting positions.
**No answer needed**

## Clear all selected positions.
**No answer needed**

## Select the value of the "Host" header and add it as a position.
**No answer needed**

## Clear this position, then click the "Auto" button again to reselect the default positions.<br/> Your editor should be back looking like it did in the first screenshot of this task.
**No answer needed**

# Attack Types Introduction
## Read the Attack Types Introduction.
**No answer needed**

# Attack Types Sniper
## If you were using Sniper to fuzz three parameters in a request, with a wordlist containing 100 words, how many requests would Burp Suite need to send to complete the attack?
**300**

## How many sets of payloads will Sniper accept for conducting an attack?
**1**

## Sniper is good for attacks where we are only attacking a single parameter, aye or nay?
**aye**

# Attack Types Battering Ram
## As a hypothetical question: you need to perform a Battering Ram Intruder attack on the example request above.<br/> If you have a wordlist with two words in it (admin and Guest) and the positions in the request template look like this:<br/> username=§pentester§&password=§Expl01ted§<br/> What would the body parameters of the first request that Burp Suite sends be?
**username=admin&password=admin**

# Attack Types Pitchfork
## What is the maximum number of payload sets we can load into Intruder in Pitchfork mode?
**20**

# Attack Types Cluster Bomb
## We have three payload sets. The first set contains 100 lines; the second contains 2 lines; and the third contains 30 lines.<br/>How many requests will Intruder make using these payload sets in a Cluster Bomb attack?
**6000**

# Intruder Payloads
## Which payload type lets us load a list of words into a payload set?
**Simple List**

## Which Payload Processing rule could we use to add characters at the end of each payload in the set?
**Add suffix**

# Practical Example


## Which Payload Processing rule could we use to add characters at the end of each payload in the set?