Just jotting a quick technique here, we can check for world writable files using the following.

`find [DIRECTORY] -perm o=w -type f 2>/dev/null`

o=w notifies us that the files listed are world writable, and leverage of these files can allow us to do basically anything with them.