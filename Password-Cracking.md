# Grabbing Password Hashes

Password hashes are stored in /etc/shadow.

# What is /etc/shadow

/etc/shadow is a file that has some wonderful encrypted passwords, alongside the usernames. This is from a process that is used to separate passwords from /etc/passwd for increased security. Shadow can only be accessed by people with root access, so we'll need to elevate beforehand. Shadow also has some very specific syntax to understand. To break each field in one line of the file down:

1. Username, directly matching passwd.

2. Encoded Password. :: means no password required to log in, :*: indicates a disabled account.

3. Number of days since 1/1/1970 since password was last changed.

4. Number of days before password may be changed (0 indicates any time).

5. Days after which password must be changed.

6. Number of days to warn user of an expiring password.

7. Number of days after password expires that the account is disabled.

8. Number of days since 1/1/1970 that an account has been disabled.

9. Reserved for future use

The encoded password field also has some mysteries of its own. All divided by `$` characters.

The first is a number that lists the hashing algorithm used. From 1-6: 1 = MD5, 2 = Blowfish, 2a = eksblowfish, 5 = SHA-256, 6 = SHA=512, $y = YesCrypt

The second field is the salt value, and the last is the hash value of the salt and the user password.

# JtR

We can run what we got from shadow with a few different programs. One here is John the Ripper. It's decently easy to understand.

`john unshadow.txt -wordlist:/usr/share/wordlists/rockyou.txt`

In this example, unshadow.txt is the file with everything I got from shadow on the target machine, and -wordlist:[path] is the wordlist I ran the hashes against. This makes the process of breaking shadow a breeze.

# Hashcat

Another program we can use is hashcat.

`hashcat -m 1800 -a 0 -o cracked.txt unshadow.txt /usr/share/wordlists/rockyou.txt`

`-m` indicates our hash mode, and `-a` being our attack mode. `-o` is our output file, then we put our file that we crack and the directory of the wordlist we run it against.