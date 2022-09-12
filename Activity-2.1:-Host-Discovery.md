In this lab we were enumerating hosts on our given range. All done on Kali Linux. Firstly, we exercised three...
# Pinging Methods
## ping
The simplest of methods. Just type `ping` and your IP addresses of choice to get results. the `-c` flag followed by a number to send a specific amount of pings, personally recommend 1 or 4. Really only useful to know if one IP is up and running.

In this activity, we wanted to ping a range of IP addresses. This can be done with a one-line bash script.

`for i in $(seq 2 50); ping 10.0.5.$i -c 1 | grep "64" | cut -d " " -f 4 >> sweep.txt`

With this script, we use integer `i` in place of the last number, as it goes through a sequence of numbers 2 through 50. We then use it with the ping command, cut down the results a bit, and have it saved to a .txt file which we can `cat` at anytime. This takes a while to go through, though.

## fping

A ping that works far better for multiple hosts. With the following command, we can do the same thing as the bash script, but much faster.

`fping -g 10.0.5.2 10.0.5.50 -qa >> sweep2.txt`

`-g` was used to define the range. `-q` disables text output from hosts and `-a` will only give us responses from hosts that are up.

## nmap

A little different but very effective, nmap scans TCP ports of hosts rather than sending and receiving ICMP packets. It's best to run the command as a sudo user, as it may not respond properly when you're not one.

Let's do what we did before, but with nmap.

``for i in $(seq 2 50); sudo nmap -sn --open 10.0.5.$i | grep 10.0.5 | cut -d " " -f 5 >> sweep3.txt``