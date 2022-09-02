# DNS Reading and Quiz 
* Domain Name System 
* Without DNS we would not be able to do our normal day to day routines 
* DNS translates domain names into IP addresses 
* The root is a dot an invisible spot at the end of every qualified domain name, the dot at the end tells the operating system the IP and if it cannot find it, it then asks the resolving name server 
* The resolving name server is either configured manually or automatically in your operating system 
* The only thing resolving name servers definitely know is where to find the root servers 
* If the root name server does not know where this is it should provide the address for the top level domain server 
* IF again cannot find this the address provided will be the authoritative name servers address 
* The registrar is in charge of recording the address of a domain name
* Then registrar then sends it to the registry to update the TLD servers so then we go back to TLD which will then send us to autorotative name server which will give us IP address of where to go 
* All parts of the DNS servers work together and without one none of them would work at all 