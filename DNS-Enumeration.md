This lab involved us probing domains via DNS servers and finding their addresses. This level of recon is necessary to find your target if you are not provided the addresses for testing purposes. We can also find other namespaces and common naming conventions via these means.

# Types of Enumeration

## Port Scanning

For one part of this lab, we had to create a port scanner in bash. This would take hosts that we open a TCP connection to and check what ports are open. The code me and my partner made used open TCP connections and an integer sequence to scan through a range of hosts we were on the network of. [Here's a link to it.](https://github.com/Tis-arch/SEC335/blob/main/week3/portscanner2.sh)

### With Nmap
We also did this with Nmap. For my deliverables, we used this to skip host discovery and to save our output in a format that we can `grep` to search easily. This also only scanned one port and only ports that were open. `sudo nmap [IP] -Pn -p [PORT] --open -oN dns-servers2.txt`

## DNS/Reverse Lookup

Here, we used NSLookup to do a similar type of thing as the last. We have the ports, but we also want to check some name records to learn what our target's called. Reverse Lookups have plenty of potential. Only polite to know the names of the soon-to-be fallen. [Here's a link to it.](https://github.com/Tis-arch/SEC335/blob/main/week3/dns-resolver.sh)

### With Nmap

We worked with Nmap with this as well. `sudo nmap -sL [NETWORK/CIDR] --dns-servers [DNS SERVER IP] | grep ".org" | cut -d " " -f 5,6` 

I used .org to grep since all of our targets are .org addresses, but anything works.

## Zone Transfer

Weaker DNS servers will allow us to zone transfer, allowing us to see their records laid bare. Ours were deliberately made easy, so we used `nslookup -type=ns zonetransfer.me
` to find our servers to forward. After transferring the server contents into a file (zt.txt in my repo), we can `cat` it with the following command to see them name records.

`cat zt.txt| grep -E  "([0-9]{1,3}[\.]){3}[0-9]{1,3}" | awk {'print $1","$5'} | grep -v ";"`