# Learning Log

## Day 1
**- What I did:**
- I finished the Linux Fundamentals Part 1 Room on TryHackMe
  
**- What I learned:**
- I learned about using Linux and its basic commands such as `whoami`, `pwd`,`ls`, `cd`, `cat`,                         `find`, `grep`.
- I learned about using operators to run commands in combination such using `&` to keep the command running in background and `&&` to run the first command and then move to next once the first is successful. Then these operators to add text to files: `>` for overwriting the file and `>>` for adding to the bottom of the file.
   
**- What confused me:**
- I was confused with grep and echo.
- `echo` is used to print or outputs the texts entered such as echo "hello world" and the command can also be used to add texts to a new file: echo "tryhackme" > thm (a new file 'thm' is created)
- i understood `>` creates the file and `echo` is used to provide the output
- grep can also be used similarly but it need the text from an actual file in order to add it to a new file such as grep "tryhackme" file.txt >> thm (this will add the lines containing the specific text included to a file called thm.
- echo "tryhackme" > thm        → writes the text into a file
- grep "tryhackme" file.txt > thm → searches file.txt, saves matching lines


## Day 2
**- What I did:**
- TryHackMe's Linux Fundamentals Part 2 is premium, so I continued OverTheWire Bandit instead (Levels 6 to 9).
  
**- What I learned:**
- `find` searches from the current directory unless you give a starting path, so `find /` searches the whole system. `2>/dev/null` hides the permission errors.
- `find` can filter by owner, group and size (`-user`, `-group`, `-size`).
- `grep "word" file` pulls one specific line out of a huge file.
- `sort | uniq -u` prints lines that appear only once. `uniq` only compares neighbouring lines, so the input must be sorted first. 
- In man pages, `[ ]` means optional and `|` inside it means "choose one", so you type the option without the brackets.
- Learned the pipe operator | where the output of the first part of the command is transferred to the second part of the command. For example: sort /home/data.txt | uniq -u
  
**- What confused me:** 
- why I got "permission denied" in another user's home directory (each level's files are private to that user), and why copying `[-u|--unique]` literally broke my command.
- I had also a small confusion with the wording of group bandit6 and user bandit7 and got stuck in bandit7 path without user access.
- A file's owner and group describe who can access it, not where it is stored. Use find / to search the whole system.


## Day 3
**- What I did:**
- Continued OverTheWire Bandit: completed Levels 9 to 12 and reached Level 13.

**- What I learned:**
- `strings <file>` prints only the readable text inside a binary file. Piping it into `grep` (`strings data.txt | grep '=='`) filters that text down. A tighter pattern means less junk.
- Base64 is an encoding, not encryption. Anyone can reverse it with `base64 -d`, and the `=` at the end is padding. Attackers hide commands in Base64, so analysts decode them.
- ROT13 shifts every letter 13 places. `tr 'a-zA-Z' 'n-za-mN-ZA-M'` does it, and running it twice gives back the original.
- `<` feeds a file into a command (the opposite of `>`).
- `cp` copies a file and `mv old new` renames it. I worked on a copy in a writable folder under `/tmp`, not on the original.
- Layered files: `file` tells you what kind of file you have, then you unwrap it with the matching tool, then run `file` again, repeating until you reach plain text.
- `gzip` and `bzip2` need the right extension (`.gz`, `.bz2`). `tar` doesn't care about extensions.

**- What confused me:**
- The ROT13 notation, `n-za-mN-ZA-M`. It's four ranges joined together, and `tr` swaps each letter in the first list for the one in the same position in the second list.
- Level 12 felt endless because I was following commands without seeing the whole process. It clicked once I understood it as one loop: `file`, unwrap, `file`.
- `gzip -d` removes the `.gz` from the name, so the result is not named after the original file.


## Day 4
**- What I did:**
- Solved Bandit Levels 16 to 20.

**- What I learned:**
- Level 16→17: used `openssl s_client` to find the right port among several candidates in a range, by testing each with a dummy value and watching for a real server response instead of an echo.
- `openssl s_client`, when run interactively, treats certain starting letters on a line (`R`, `Q`, `k`, `K`) as special session commands rather than data to send. My bandit16 password started with a lowercase `k`, so it kept getting intercepted as a `KEYUPDATE` command instead of reaching the server. Fixed by piping the password in instead of typing it: `echo "password" | openssl s_client -connect host:port -quiet`.
- Level 16→17's answer was an SSH private key, not a password. Recognised it by its `-----BEGIN OPENSSH PRIVATE KEY-----` header.
- Pasted SSH keys can pick up hidden `\r` (carriage return) characters, which breaks their format even though the text looks identical. Fixed with `tr -d '\r' < file > cleanfile`.
- Level 17→18: `diff -u old new` compares two files and shows what changed, with `-` for removed lines and `+` for added lines.
- Level 18→19: appending a command directly to an `ssh` call, e.g. `ssh user@host 'cat readme'`, runs just that one command remotely without opening a full interactive session. Needed here because a normal login immediately logged back out.
- Level 19→20: the SUID bit (`s` instead of `x` in permissions, e.g. `rws`) means a binary runs with its **owner's** privileges, not the person running it. Used a SUID binary to read a file I otherwise couldn't access.

**- What confused me:**
- Why `openssl s_client` kept printing "KEYUPDATE" instead of sending my password; turned out it was treating the first letter of my password as a command.
- Why the key file said "invalid format" even though it looked identical to the original when printed.
- Had to look up the exact `ssh user@host 'command'` syntax and the SUID concept, since I hadn't seen them before.
