# Notes on "Deeper Look Into DNS" assignment 
* Although in my capture DNS only used UDP protocol it also uses TCP protocol for zone transfer 
* Filter for just dns packets would be "dns" 
* If you want to find authoritative name servers for the top level domain, you go down to querys and then click on "authoritative name servers" 
* To tell if a server is authoritative in the response you go underneath "flags" header, click on it and there will be a section called "authoritative" in there you will see if the server is authoritative or not 
# Different types of DNS Records 
* AAAA Record: This is similar to the A record as it still goes to an IP address however, instead of IPv4, AAAA shows direct us towards IPv6 addresses. This can be good because there are more unique IP addresses possible in an IPv6 than there are in an IPv4 address. 
* NS Record: Shows something like an application where it can find the IP address for a domain name. 
* MX Record: Also known as “Mail Exchange Record”. Basically what a MX Record is it defines where an email would go through for a domain. Without MX Record we would not be able to send emails to a mail server. 
* TXT Record: Also known as Text Record, TXT Record mainly is a way to approve authentication to your domain or email security. It does this by letting you send information in text form that you can add to your domain.
