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


## Day 5
**- What I did:**
- Solved Bandit Levels 21, 22, and 23.

**- What I learned:**
- **Level 21:** Used `tmux` to run two terminal sessions at once inside a single SSH connection — one running `nc -l -p <port>` as a listener, the other running the SUID binary `suconnect <port>`. The binary connects to the listener, reads a password, verifies it, and sends back the next level's password if correct.
- `nc -l -p <port>` can fail with "Address already in use" if another service already occupies that port — had to try a few ports before finding a free one.
- Learned to double-check I was sending the *actual* password, not a leftover placeholder, when piping values into commands.
- **Level 22:** Cron jobs are defined in files under `/etc/cron.d/`, and a single file can hold multiple schedule lines — `@reboot` (runs once at startup) and `* * * * *` (runs every minute, five fields: minute hour day month weekday). Checked all the lines in the file, not just the first one.
- Found that the cron job's script copied a password into a file in `/tmp` with loose permissions (644), making it readable by any user on the system — a real security misconfiguration.
- **Level 23:** A script run by cron executes as whatever user the cron job specifies, *not* as whoever happens to read or run the script manually. The script computed a filename based on `whoami`, so running it myself (as bandit22) only recreated my own password file. Had to manually calculate what the script would compute *for bandit23* (by substituting the username into the same `echo | md5sum` logic) without actually being bandit23, then wait for the cron job's own scheduled run to create that file, since I didn't have permission to create it myself.

**- What confused me:**
- Level 22: initially only noticed the `@reboot` line in the cron file and missed the second, more relevant line that ran every minute.
- Level 23: tried running the script's own commands myself and got my own password back, before realising the script's logic depends on *who runs it*, not who's reading the script.


## Day 6
**- What I did:**
- Solved Bandit Level 23 by writing my own shell script, which cron ran as the next user.

**- What I learned:**
- A cron job runs its script as the user named in the cron line, not as the person who copied or edited it. The script then uses that user's permissions.
- A shell script is a text file of commands. It starts with `#!/bin/bash`, and it needs execute permission before it can run.
- `touch` creates an empty file, `mkdir` creates a folder, and `nano` edits a file.
- `chmod` takes three digits for owner, group, and others. Each digit is a sum: read = 4, write = 2, execute = 1. For example, `605` gives the owner read and write, the group nothing, and others read and execute.
- The last three letters in `ls -l` show what "others" can do. Cron usually runs as "others" relative to the file's owner, so that digit matters most.
- `cp` keeps the permissions of the file it overwrites, so I had to set permissions again on the copy.
- A file's owner is different from the user that runs it. Cron checked the owner of the file, then ran it as the user in its config line.

**- What confused me:**
- Which input file the script should read. I first tried the cron folder itself instead of the password file.
- The output file almost overwrote my own script, because I pointed the output at the script's filename.
- How to set permissions. I changed the owner's permissions instead of the others' permissions at first, so cron couldn't run the script or write output.
- `nano` showed a warning about `.local` for the Bandit user. It didn't affect the file.


## Day 7
**- What I did:**
- Solved Bandit Level 24 → 25 (PIN brute-force over a local service) and Level 25 → 26 (escaping a restricted login shell). Started Level 26 → 27 (setuid binary `bandit27-do`), not solved yet.

---

**Level 24 → 25: PIN brute-force**

**- What I learned:**
- Found the open ports in a range with `nmap -p 31000-32000 localhost`. `-PS` is a host discovery flag, not a port range, so `-p` is the one to use.
- Tested the service by hand first with `nc -N localhost <port>`, sending one guess and reading the reply. `-N` closes the connection after the server replies, so each guess gets a clean connection.
- A `for` loop runs the same commands for each item in a list: `for x in <list>; do ... done`. `$(seq -w 0 9999)` generates the four-digit PIN list with leading zeros.
- `grep -v` hides lines that match a pattern. `-e` lets you hide more than one, such as the repeated banner and the "Wrong" message, so the real reply stands out.
- The success reply was different from the failure replies, so filtering out the failures revealed the answer.

**- Commands I used:**
```
nmap -p 31000-32000 localhost                              # scan a port range
echo "<password> 0000" | nc -N localhost <port>            # test one guess by hand
seq -w 0 9999 | head -3                                    # check the PIN list
for pin in 0 1 2; do echo "<password> $pin" | nc -N localhost <port>; done
for pin in $(seq -w 0 9999); do echo "<password> $pin" | nc -N localhost <port>; done | grep -v -e Wrong -e "pincode checker"
```

**- What confused me:**
- I didn't know `for` loops, and wasn't sure whether I needed `nc`, `tmux`, or both. Building the loop in small steps made it manageable.
- I stopped the loop early because it looked endless. It was finite (10,000 guesses).

---

**Level 25 → 26: restricted login shell**

**- What I learned:**
- A user's login shell is the last field of their entry in `/etc/passwd`. For bandit26 it pointed to `/usr/bin/showtext`, a script, not a normal shell like `/bin/bash`.
- The script ran `more` on a text file using `exec`, which replaces the script with `more`. When `more` exited, the session closed.
- Shrinking the terminal window made `more` pause at `--More--`, which kept the session open.
- `more` can run a shell command with `!`, but the output was redrawn over and hard to read. Pressing `v` opened the file in `vi`. Inside `vi`, `:set shell=/bin/bash` followed by `:shell` gave a normal shell.
- SSH from inside the Bandit server to its own hostname is blocked as "localhost." To use a key found on the server, I copied it to my Mac with `scp` and connected from there.
- Writing to `/tmp` and reading it back didn't work, because read access to `/tmp` is disabled for players.

**- Commands I used:**
```
grep bandit26 /etc/passwd                                  # find the login shell
cat /usr/bin/showtext                                      # read the script it runs
more /usr/bin/showtext                                     # page through it safely
scp -P 2220 bandit25@bandit.labs.overthewire.org:~/bandit26.sshkey .   # copy key to my Mac
chmod 600 bandit26.sshkey                                  # lock down the key
ssh -i bandit26.sshkey bandit26@bandit.labs.overthewire.org -p 2220
v                                                          # inside more: open file in vi
:set shell=/bin/bash                                       # inside vi (press Esc first)
:shell                                                     # inside vi: open a shell
ls
cat /etc/bandit_pass/bandit26
```

**- What confused me:**
- The `!` route kept failing because the output was drawn over before I could read it. I tried several approaches before finding `v`, then `vi`.
- The SSH command failed twice: first because I left out `-i`, then because I ran it from inside the server.


## Day 8
**- What I did:**
- Completed OverTheWire Bandit: Levels 26 → 27 through 32 → 33, which finishes the game (Levels 0 to 33).

---

**Level 26 → 27: restricted shell, again**
**- What I learned:**
- The login as `bandit26` ran a pager, so I escaped to a normal shell through `vi` again (see the Level 25 → 26 notes). From there I used the setuid helper `bandit27-do` to read the next password.

*Commands I used:*
```
ls
cat text.txt
./bandit27-do cat /etc/bandit_pass/bandit27
```

---

**Level 27 → 28: cloning a git repo over SSH**
**- What I learned:**
- A git URL with a custom port puts the port between the hostname and the path: `ssh://user@host:port/path`. Putting `:2220` at the end made git look for a folder with that name.
- Clone to my own machine, not the Bandit server. The password was in the latest `README`.

*Commands I used:*
```
git --version
git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
cd /Users/<me>/Downloads/repo
ls
cat README
```

*Mistakes:*
- `git clone ...repo:2220` cloned into a folder called `2220` and used port 22, which the server rejected.
- `cd /repo` and `cd /Downloads/repo` failed because absolute paths start at the root of the disk, not the Downloads folder.

---

**Level 28 → 29: password removed from the latest commit**
**- What I learned:**
- The latest version of a file can be clean while older commits still hold the secret. `git log` lists the commits, and `git show <hash>` displays what each one changed.

*Commands I used:*
```
git log
git show <hash>
```

---

**Level 29 → 30: a branch that isn't checked out**
**- What I learned:**
- `git log` only shows the branch you have checked out. `git log --all` shows commits on every branch.
- `git branch -a` lists local and remote branches. `git tag` lists tags, and a tag can point to a commit with a name that doesn't look like a branch.
- A commit on `origin/dev` held the password, even though `master` didn't.

*Commands I used:*
```
git clone ssh://bandit29-git@bandit.labs.overthewire.org:2220/home/bandit29-git/repo
git log --all --oneline
git branch -a
git tag
git show <tag-name>
git show <hash-of-origin-dev-commit>
```

*Mistakes:*
- I cloned into `repo2`, but the server's folder is called `repo`. The name in the URL must match the server.
- My first clone attempts were into folders that already existed on my Mac, which caused confusion.

---

**Level 30 → 31: a secret in a tag**
**- What I learned:**
- The README was empty, and the password was stored as a tag, not in the files or the commit messages. `git show <tag>` printed it directly.

*Commands I used:*
```
git log
git log --all --oneline
git tag
git show <tag-name>
```

---

**Level 31 → 32: pushing a file that's in `.gitignore`**
**- What I learned:**
- `.gitignore` can list patterns like `*.txt` that git skips when adding files. `git add -f` forces git to add an ignored file.
- Git needs a name and email on each commit. I set mine with `git config`, using a placeholder email.
- The push to the server went through a check. The server printed the next password in the `remote:` lines, even though it rejected the push itself with `pre-receive hook declined`.

*Commands I used:*
```
cat .gitignore
touch key.txt
cat > key.txt        # type the content, then Ctrl+C to exit
git add key.txt      # refused, because .gitignore ignores *.txt
git add -f key.txt
git config user.name "<name>"
git config user.email "<email>"
git commit -m "Add key.txt"
git push origin master
```

---

**Level 32 → 33: the uppercase shell**
**- What I learned:**
- Level 32 gave an uppercase shell, which converts the commands I type to uppercase, so `ls` became `LS` and failed.
- Typing `$0` started a new shell from the program name, and that shell didn't have the uppercase conversion. That escape gave me `whoami` as `bandit33` and a normal shell.

*Commands I used:*
```
ls
pwd
whoami
man bash      # to look up what $0 means
$0
cat /etc/bandit_pass/bandit33
```

---

**Game complete: Bandit Levels 0 to 33 are done.**

**- What confused me:**
- Level 27 → 28: the port in the git URL. The port goes before the path, not at the end.
- Level 29 → 30: which branch held the password. `git log --all` made it visible.
- Level 31 → 32: why the push was rejected, even though the password was printed. The rejection was the server's check, not a failed password.
- Level 32 → 33: why every command was rejected. The uppercase conversion only applied to the commands I typed.
