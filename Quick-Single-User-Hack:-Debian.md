A quick lab provided me some insight with how to break into any Debian-based box (Kali specifically). It's a short but funky hack.

# How do?

First, reboot the box. While it's booting, hit spacebar to bring up a menu. We are presented two options in this sort of recovery mode, but we want to pick Kalu GNU/Linux by highlighting it and hitting E.

What we get is the contents of a file related to booting. We need to go down to the end of the line that starts with `linux` and ends in `splash.` Add `init=bin/bash` to give us access to the shell and hitting `ctrl + x` to save and boot with those options. We are now greeted by a command line.

However, we can't exactly *do* anything. Yet. We need to type `mount -rw -o remount /` and we'll have more proper root access. With this, we can change the root password and log in with it. 

Now, issue a `sync` and `umount /`, and reboot the box. Welcome home.