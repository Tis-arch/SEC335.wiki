We've been given free reign to target a server without much of any info at all, aside from the hint that we're gonna be using SQL Injection.

## Target IP

10.0.5.31. I did a lookup of the range and manually used sudo nmap -sV with 10.0.5.*. Then I manually checked each with the -A flag until I found one with the hostname SRV-GLOIN.

## Open Ports

With that previous nmap -sV command, I found 22, 443 and 3389 were open. I tried using a browser to navigate to 443, to find that I couldn't resolve the domain, since I wasn't using https. This also signifies that SSH and RDP are open, with 3389's service showing us that it's running a Windows server.

## Injecting the Home Page

The attack I used was quite basic, but I wanted to know more about the page itself. I used `dirb` on the page to get some directories starting from entrance_exam, and found an admin directory stemming off of there with a login page. And so it began, as there's some common tactics we can use for admin break-ins. A basic command works for this, `admin'  or '1'='1` 

Now we have admin access.

## Exploitation

My partner and I looked through ExploitDB and found a union based exploit that matches the version of the Simple Entrance Exam format the page uses. https://www.exploit-db.com/exploits/50398

This was (starting with the full admin url):

`view_enrollee.php?id=1'+UNION+SELECT+1,2,3,4,5,6,password,username,9,10,11,12,13,14,15+FROM+admin_list;`

We have some interesting credentials, including a hashed password that is in the Email field. We can run this through hashcat.

```
echo "4214db3884e9cd913b49b5b44e49ae96" > gloin.txt
hashcat -m 0 -a 0 -o gloin-pass.txt gloin.txt /usr/share/wordlists/rockyou.txt
```

Our password came out to be Moira2Featon6. Port 22 is open, so we can use SSH, and I did so into powershell, got the root flag and then navigated to /Users/ and found `gloin`, who had the user flag.

## Flags

User: "3eb419b6-813d-4fcf-995e-b0b960c83457"
![image](https://user-images.githubusercontent.com/71024428/201505508-2711aff0-c1bb-4c38-afe8-71f435b23654.png)


Root: "a7ce6b81-8c2b-4b67-931b-838d6e88cd95"
![image](https://user-images.githubusercontent.com/71024428/201505533-fe79df0f-9646-4845-a518-8e8ad12a174e.png)

## How The Admin Could Have Done Better

Closing SSH and RDP is a start. The hash had no salt on it, though that wouldn't have slowed us down too much. As well, the has was in MD5, not SHA512 or anything on that level. More protection starts with the basics, especially changing the format of the site from the defaults to throw people off the scent.

## Reflection

This was a fun lab! My only real hiccups were with finding the exploit itself but that didn't take too long. That and resolving the site, but a bit of reading into the error message I got lead me directly to the answer.







no i didn't delete user flag
