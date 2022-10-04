With some of the brute force tools from last time, this lab we went through some password options to help the process of brute force password guessing. I wanted to use Medusa for this lab, but the website we were breaking into had the site under a directory, which Medusa can't work with. Instead, I used Hydra.

# CEWL Word Grabber

`cewl -d 1 http://10.0.5.21/bios/bilbo -w bilbo-passwd-long.txt`

With this command, we use CEWL to pull down a list of words from a URL we feed into it. The `-d` flag sets depth, so I set it to 1 to only grab words from this page. The `-w` flag is used to specify output file. For our password lists, we want to shorten this list to at most 20 letters (for lab purposes). We can check the word count with `wc`.

# RSMangler

`rsmangler -f bilbo-passwd-short.txt -m 9 -x 12 -l -s -e -i -p -u  -a --o bilbo-passwd-mangled.txt`

RSMangler is a program that goes through password lists with the words you provide, and mangles them into different forms like leetspeak. It takes a file you input, and outputs it into another, with all of its flags on by default. To break the ones I used down:

`-f` and `-o` are `file` and `output` respectively.

`-m` is the minimum word length and `-x` is the maximum.

`-l` is lowercase and `-u` is uppercase, allowing both to be used with `-s`, which allows cases to be swapped.

`-e` allows the -ed suffix to be appended to any of the words. `-i` is similar, appending -ing.

`-p` allows it to permutate every word.

[This text will take you to the Kali.org section on RSMangler.](https://www.kali.org/tools/rsmangler/)

# Hydra on HTTP

I used Hydra last time, so you can find the flag meanings in the Cupcake page, but this command was used for enumerating the words. The only difference here is we're using the `http` protocol, not `ssh` As a refresher:

`hydra -l bilbo -P bilbo-passwd-mangled.txt 10.0.5.21 -s 80 -f http-get /admin/`

Here we take our login and password, send it to a specific directory of an http page (and port 80), and we get the same output as we did with the last one. Remember to make a new line with the mangled file underneath the words, or we will potentially have a false positive.