## Passive vs Active Reconnaissance

Passive reconnaissance involves gathering information about the target without directly interacting with it.
Methods of Passive Reconnaissance:
* Whois
* Netcraft
* DNSrecon
* DNSDumpster
* Wafw00f
* Sublist3r
* Google Dorking

Active reconnaissance involves directly interacting with the target to gather information.
* DNS Zone Transfer Attacks
* Nmap

## Whois
Provides information about the domain registration. Will also tell you if the site is using a proxy like Cloudflare.
Can include things like emails or physical addresses.

## Website Footprinting With Netcraft
Finds out what technologies and infrastructure is ran on a website. You can see SSL/TLS, certificates, checks for a few vulnerabilities, hosting history, issuing organization, web trackers, etc.You can also see the validity period.

You can see the server-side and client-side services running. You can also see PHP applications like Wordpress, which use MySQL or MariaDB. 

## DNSrecon
Is a python script that allows you to check all NS Records for Zone Transfers. Such as MX, SOA, NS, A, AAAA, SPF, and TXT. 

## DNSDumpster
Free domain research tool to discover hosts related to the Domain. 
Can also find subdomains
Can perform tracepaths
You can get the DNSDumpster graphs of the entire domain scanned. In the case of hackersploit, the mail server is NOT protected by CloudFlare. 

## Web Application Firewall (WAF) Detection with wafw00f
Sends a normal HTTP request and analyzes the response to identify a number of WAF solutions. Helps you figure out if a web application is protected by a WAF. It also tells you the actual Web Application Firewall that is protecting the site. 
Wafw00f comes prepackaged with Kali and you can run
```wafw00f website.com```

Doing the exact same command but with -a at the end will test for all possible WAF instances.



