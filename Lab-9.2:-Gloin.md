We've been given free reign to target a server without much of any info at all, aside from the hint that we're gonna be using SQL Injection.

## Target IP

10.0.5.31. I did a lookup of the range and manually used sudo nmap -sV with 10.0.5.*. Then I manually checked each with the -A flag until I found one with the hostname SRV-GLOIN.

## Open Ports

With that previous nmap -sV command, I found 22, 443 and 3389 were open.