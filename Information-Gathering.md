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
```Dnsrecon -d website.com```

## DNSDumpster
Free domain research tool to discover hosts related to the Domain. 
Can also find subdomains
Can perform tracepaths
You can get the DNSDumpster graphs of the entire domain scanned. In the case of hackersploit, the mail server is NOT protected by CloudFlare. 

## Web Application Firewall (WAF) Detection with wafw00f
Sends a normal HTTP request and analyzes the response to identify a number of WAF solutions. Helps you figure out if a web application is protected by a WAF. It also tells you the actual Web Application Firewall that is protecting the site. 
Wafw00f comes prepackaged with Kali and you can run
```wafw00f website.com```

Doing the exact same command but with ```-a``` at the end will test for all possible WAF instances.

## Subdomain Enumeration With Sublist3r 
Sublist3r enumerates subdomains using OSINT. It helps pentesters collect and gather subdomains for the domain they are targeting. It also enumerates subdomains using Netcraft, Virustotal, ThreatCrowd, DNSdumpster, and ReverseDNS.

-d specifies the domain, and -e specifies the engines. It will try to perform searches across the engines specified to see if they were indexed at some point in time. 

## Google Dorking
Open up Google. Let’s say our target is INE. You can type in ine.com and hit search. Not really giving you good information. If you wanted to limit all results to that domain, you can do ```site:ine.com```

This allows you to see more information, including some subdomains. If you wanted to look for specific results and limit it to ine.com. If you were looking for an admin panel, you could do:
```site:ine.com inurl:admin```


If you’re looking for a forum, you could do inurl:forum. If you wanted to enumerate subdomains via google, you can do 
```site:*.ine.com```

You can then add the ```inurl:admin``` or ```intitle:admin``` filter. You can also limit the results to ```filetype:pdf```

A common vulnerability with web server is “directory listing” being on. Means you can go through the index of a web server. ```intitle:index``` of

```cache:ine.com``` allows you to see old google web caches of certain websites. You can also use the wayback machine. 

A few more examples that can be helpful are ```inurl:auth_user_file.txt``` and ```inurl:passwd.txt```

www.exploit-db.com/google-hacking-database

## Email Harvesting with theHarvester
Works similarly to Sublist3r by utilizing search engines and publicly available databases to find emails that might have been leaked.

```theHarvester -d hackersploit.org -b google,linkedin```

## DNS Zone Transfers
DNS is used to resolve domain names to IP addresses (which we know.)
A DNS Server is a massive database containing domain names and their corresponding IP addresses. Google is 8.8.8.8, etc.

* A - Resolves a hostname or domain to an IPv4 address
* AAAA - Resolves a hostname or domain to an IPv6 address
* NS - Reference to the domains nameserver
* MX - Resolves a domain to a mail server
* CNAME - Used for domain aliases
* TXT - Text record
* HINFO - Host information
* SOA - Domain Authority
* SRV - Service Records
* PTR - Resolves an IP address to a hostname

DNS Interrogation is the process of enumerating DNS records for a specific domain.
The objective of DNS interrogation is to probe a DNS server to provide us with DNS records for a specific domain.
This process can provide important information like the IP address of a domain, subdomains, mail server addresses, etc. 

DNS Server Admins may want to copy zone files from one DNS server to another. This is known as a zone transfer. If misconfigured or unsecured, this can be abused by attackers to copy the zone file from the primary DNS server to another DNS server. This provides pentesters with a holistic view of an organization’s network layout. 

Digi.Ninja / ZoneTransfer.me website. Used to teach students about DNS security and DNS zone transfers.
Dnsenum is a good command to perform DNS zone transfers as well as performing DNS bruteforce attacks. 

## Host Discovery With Nmap
I love Nmap. It’s one of my favorite tools. 

Basic Scanning Options:
* -sP (Ping Scan): Detect which hosts are up.
* -sL (List Scan): List targets to scan.
* -sn (No Port Scan): Ping scan without port scan.

```Sudo nmap -sn 192.168.x.x/24```

Netdiscover is a good tool for host discovery. You might need to install it (```sudo apt-get install netdiscover -y```)

It works by sending ARP requests across the network. 
```Sudo Netdiscover -i eth0 -r 192.168.x.x/24```

## Port Scanning With Nmap
The -Pn flag is used to disable host discovery. When you use -Pn, Nmap assumes that the specified hosts are up and skips host discovery. Useful in situations where pinging hosts is not allowed or not possible (when the firewall blocks ICMP).
```Sudo nmap -Pn 192.168.x.x```

The -p flag allows you to specify the specific port (like 80 for HTTP, 443 for HTTPS, 22 for SSH, etc).

The -F flag means “Fast Scan” which will only scan the top 100 ports that are commonly used.

The -sU flag means you can do UDP scans (nmap by default just does TCP)

The -v flag increases verbosity. This will display outputs while the command is running to get more behind the scenes information. 

The -sV flag is a Service Version scan. You can run this on specific ports to see what is running on them. Running this with verbosity would be smart. 

The -sC flag runs a list of nmap scripts on the open ports in order to enumerate more information from these ports. 

The -O flag in nmap is used to enable OS detection. 

The -A flag combines OS detection, version detection, script scanning, and traceroute. 

The -T flag is used to control the timing and performance of scans. The -T option takes a value from 0 to 5, with each level representing a different timing template.

Timing Levels
* -T0 (Paranoid): Extremely slow, for IDS evasion. Sends packets at very long intervals.
* -T1 (Sneaky): Slow, useful for evading intrusion detection systems (IDS).
* -T2 (Polite): Slower, reduces network load and avoids detection.
* -T3 (Normal): Default scan timing, a balance between speed and stealth.
* -T4 (Aggressive): Faster, but may be detected by IDS; used for quicker scans.
* -T5 (Insane): Very fast, but more likely to be detected and may cause network disruption; used for extremely fast scans on local networks.

The -oN flag is used to save the scan results in a normal (human-readable) output format to a specified file.



