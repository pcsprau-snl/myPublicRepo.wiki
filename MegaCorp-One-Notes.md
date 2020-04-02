kali@kali:~$ host megacorpone.com
* megacorpone.com mail is handled by 20 spool.mail.gandi.net.
* megacorpone.com mail is handled by 50 mail.megacorpone.com.
* megacorpone.com mail is handled by 60 mail2.megacorpone.com.
* megacorpone.com mail is handled by 10 fb.mail.gandi.net.

kali@kali:~$ host www.megacorpone.com

www.megacorpone.com has address 38.100.193.76



* Most email addresses are first initial and last name, but older ones may just be first name
* They all have twitter accounts
* The company has facebook, twitter, two others
* **whois** www.megacorpone.com

ali@kali:~/workspace$ whois megacorpone.com
   Domain Name: MEGACORPONE.COM
   Registry Domain ID: 1775445745_DOMAIN_COM-VRSN
   Registrar WHOIS Server: whois.gandi.net
   Registrar URL: http://www.gandi.net
   Updated Date: 2019-12-31T09:54:02Z
   Creation Date: 2013-01-22T23:01:00Z
   Registry Expiry Date: 2023-01-22T23:01:00Z
   Registrar: Gandi SAS
   Registrar IANA ID: 81
   Registrar Abuse Contact Email: abuse@support.gandi.net
   Registrar Abuse Contact Phone: +33.170377661
   Domain Status: clientTransferProhibited https://icann.org/epp#clientTransferProhibited

   **Name Server: NS1.MEGACORPONE.COM**

   **Name Server: NS2.MEGACORPONE.COM**

   **Name Server: NS3.MEGACORPONE.COM**

   DNSSEC: unsigned
   URL of the ICANN Whois Inaccuracy Complaint Form: https://www.icann.org/wicf/
he Registry database contains ONLY .COM, .NET, .EDU domains and
Registrars.
Domain Name: megacorpone.com
Registry Domain ID: 1775445745_DOMAIN_COM-VRSN
Registrar WHOIS Server: whois.gandi.net
Registrar URL: http://www.gandi.net
Updated Date: 2020-03-26T09:41:40Z
Creation Date: 2013-01-22T23:01:00Z
Registrar Registration Expiration Date: 2023-01-22T23:01:00Z
Registrar: GANDI SAS
Registrar IANA ID: 81
Registrar Abuse Contact Email: abuse@support.gandi.net
Registrar Abuse Contact Phone: +33.170377661
Reseller: 
Domain Status: clientTransferProhibited http://www.icann.org/epp#clientTransferProhibited
Domain Status: 
Domain Status: 
Domain Status: 
Domain Status: 
Registry Registrant ID: 
Registrant Name: **Alan Grofield**
Registrant Organization: MegaCorpOne
Registrant Street: 2 Old Mill St
Registrant City: Rachel
Registrant State/Province: Nevada
Registrant Postal Code: 89001
Registrant Country: US
Registrant Phone: +1.9038836342
Registrant Phone Ext:
Registrant Fax: 
Registrant Fax Ext:
Registrant Email: 3310f82fb4a8f79ee9a6bfe8d672d87e-1696395@contact.gandi.net
Registry Admin ID: 
Admin Name: **Alan Grofield**
Admin Organization: MegaCorpOne
Admin Street: 2 Old Mill St
Admin City: Rachel
Admin State/Province: Nevada
Admin Postal Code: 89001
Admin Country: US
Admin Phone: +1.9038836342
Admin Phone Ext:
Admin Fax: 
Admin Fax Ext:
Admin Email: 3310f82fb4a8f79ee9a6bfe8d672d87e-1696395@contact.gandi.net
Registry Tech ID: 
Tech Name: **Alan Grofield**
Tech Organization: MegaCorpOne
Tech Street: 2 Old Mill St
Tech City: Rachel
Tech State/Province: Nevada
Tech Postal Code: 89001
Tech Country: US
Tech Phone: +1.9038836342
Tech Phone Ext:
Tech Fax: 
Tech Fax Ext:
Tech Email: 3310f82fb4a8f79ee9a6bfe8d672d87e-1696395@contact.gandi.net
Name Server: NS1.MEGACORPONE.COM
Name Server: NS2.MEGACORPONE.COM
Name Server: NS3.MEGACORPONE.COM

## Google Hacking - see google hacking database for more
site:megacorpone.com   :  limits search to a single domain

filetype: php          :  limits search to a specified file type

-filetype:http         :  Don't included specified file type
 
intitle:"index of" "parent directory"


**Interesting finds:**

http://siem.megacorpone.com/ossim/session/login.php

http://vpn.megacorpone.com/admin/

### employees not listed on the website:
Stan Denvers

Mike Schneakins

Tanya Rivera - Lead developer trivera@megacorpone.com

Tom Hudson - lead designer thudson@megacorpone.com

Matt Smith - marketing - msmith@megacorpone.com

xampp.users (Tanya Rivera)
trivera:$apr1$A0vSKwao$GV3sgGAj53j.c3GkS4oUC0


## netcraft
https://searchdns.netcraft.com

## recon-ng

### kali@kali: theharvester -d megacorpone.com -b google

-] Starting harvesting process for domain: megacorpone.com

[-] Searching in Google:
	Searching 0 results...
	Searching 100 results...
	Searching 200 results...
	Searching 300 results...
	Searching 400 results...
	Searching 500 results...

 Harvesting results


[+] Emails found:
------------------
joe@megacorpone.com
mcarlow@megacorpone.com
first@megacorpone.com
 
[+] Hosts found in search engines:
------------------------------------

Total hosts: 15

[-] Resolving hostnames IPs... 
 
50mail.megacorpone.com : empty
60mail2.megacorpone.com : empty
Ns1.megacorpone.com : 38.100.193.70
Siem.megacorpone.com : 38.100.193.89
Www.megacorpone.com : 38.100.193.76
admin.megacorpone.com : 38.100.193.83
beta.megacorpone.com : 38.100.193.88
fs1.megacorpone.com : 38.100.193.82
name.megacorpone.com : empty
ns1.megacorpone.com : 38.100.193.70
ns2.megacorpone.com : 38.100.193.80
ns3.megacorpone.com : 38.100.193.90
pdc.megacorpone.com : empty
support.megacorpone.com : 173.246.47.170
www.megacorpone.com : 38.100.193.76
kali@kali:~$ 
