In this lab, we used Metasploit to break into a box.

## General Steps

Metasploit allows you to search Exploitdb via a terminal, and use the files to target a server. We can open it using `sudo mfsconsole` and in there, search a keyword with `search [KEYWORD]` to find exploits based on what we know is running.

![image](https://user-images.githubusercontent.com/71024428/207081602-77ea4e7a-c417-406d-bf73-648be6c8d061.png)

As you can see here, I used a search, then used `info [RESULT NUMBER]` to see what the exploit was all about. We can then select it with `use [RESULT NUMBER]`

To target a server, we need to change the options after we enter the exploit console itself. We can see applicable options with `show options` and set the respective options with `set [OPTION] [VALUE]`. This lab had stuff like USERNAME, PASSWORD and RHOSTS as options. Then all we have to do is run `save` and `exploit` to initiate the exploit. Steps from here depend on the exploit.

## Reflection

While there's more satisfaction in manual discovery, Metasploit saves time, which you need for pentests. Having it as something to jump off of is where I can see it being most valuable, as every system has specific things that they're vulnerable to, more so than known exploits.