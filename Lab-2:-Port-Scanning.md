This lab involved us messing with a Windows 10 machine with open ports with Kali Linux. To start, we opened a few ports.

# Opening the Window

## Remote Desktop Protocol

Early on, we were tasked with enabling RDP on the windows machine. This can be found via a GUI, but we're spicy, so we're gonna use PowerShell.

```
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

These two lines shoved into PS will open our machine to connections, and enable RDP through any walls on the machine's end. 

With Kali, we can then RDP into the machine with Remmina, which can be installed with `sudo apt-get remmina`. Before we attempt connection, however, we should actually check that the port is open to us. We'll do this with nmap.

``sudo nmap 10.0.17.x -p 3389``

3389 is the port that we open for RDP connections.

## File and Print Sharing and Network Discovery

I did the next task via the GUI. Under `Control Panel > Network and Sharing Center > Advanced Sharing Settings` , we can open the private drop down menu and open the protocols. This will open ports 135, 139 and 445.

# Gleaning Information

We can use nmap to get a LOT of information from these scans. In this lab, we used the `-s` `-V` and `-A` flags. First, however, you should see this.

`sudo nmap (IP here) -p 1-6000`

This command is a normal nmap scan of ports, but we're using it to scan a range of ports, 1 to 6000. Very useful for enumerating open ports.

Now, for our flags. We used `-s` in tandem with `-V`, to get a verbose report (-s). `-V` is used to get the name of the version of the service provided by the port. We also seperately used `-A` to get OS Detection, Version Detection, Script Scanning and a Trace Route command all in one. It's a lot of info and isn't always correct (OS Detection said the system was running windows XP. **All of these flags are added to the end of the command previously provided.**