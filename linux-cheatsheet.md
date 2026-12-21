# Linux Cheat Sheet for SOC Work

My personal reference of Linux commands, built while learning on TryHackMe and OverTheWire. Each section has the command, what it does, and an example.

> Tip: use `man <command>` or `<command> --help` to see every option for any command.

---

## 1. Navigation

| Command | What it does | Example |
|---|---|---|
| `pwd` | Shows the current directory (where am I?) | `pwd` |
| `whoami` | Shows the current logged-in user | `whoami` |
| `ls` | Lists directory contents | `ls /etc` |
| `cd` | Changes directory | `cd /etc` |

**Useful `ls` options**
- `ls -l` : long format (permissions, owner, size, date)
- `ls -a` : include hidden files
- `ls -t` : sort by last modified time (newest first)
- `ls -r` : reverse the order
- `ls -rtl` : oldest first, long format

**Useful `cd` shortcuts**
- `cd -` : go back to the previous directory
- `cd ..` : go up one level
- `cd ~` : go to your home directory

**Key directories**
- `/` : the root of the whole file system; every other directory sits under it
- `/root` : the home directory of the root (administrator) user, which has unrestricted privileges
- `/etc` : configuration files
- `/var/log` : system and application logs (very important for SOC work)

---

## 2. Working with Files and Directories

| Command | What it does | Example |
|---|---|---|
| `mkdir` | Makes a directory | `mkdir test` |
| `touch` | Creates an empty file | `touch test.txt` |
| `cp` | Copies files or directories | `cp test.txt /home/user/Desktop` |
| `mv` | Moves (or renames) a file | `mv old.txt new.txt` |
| `rm` | Removes a file | `rm test.txt` |
| `rmdir` | Removes an empty directory | `rmdir stars` |
| `file` | Tells you what kind of data a file holds | `file test.txt` |

**`cp` options**
- `-r` : copy directories and their contents
- `-i` : ask before overwriting

**Copying and renaming**
- `cp data.txt /tmp/mydir/` : copy a file into a folder (the original stays)
- `cp data.txt /tmp/mydir/copy.txt` : copy and give it a new name
- `mv old.txt new.txt` : rename a file (`mv` "moves" it to the new name)
- `mkdir /tmp/mydir` : make a working folder where you're allowed to write

**`rm` options**
- `rm -r folder` : remove a directory and everything inside it
- `rm -rf folder` : same, but never asks. **There is no undo, so be careful.**

**Wildcard `*`** means "everything that matches", so one command can act on many files, e.g. `rm *.log`.

**Special filenames**
- A file called `-` : open it with `cat ./-`
- `./` points to the current folder and fixes problems with names that start with a dash
- Names with spaces: wrap them in quotes, e.g. `cat "my file.txt"`

---

## 3. Reading Files

| Command | What it does | Example |
|---|---|---|
| `cat <file>` | Prints a whole file | `cat sample.txt` |
| `head <file>` | Shows the first 10 lines | `head -n 5 sample.txt` |
| `tail <file>` | Shows the last 10 lines | `tail -n 5 sample.txt` |
| `nl <file>` | Prints a file with numbered lines | `nl sample.txt` |

To read a file in another directory, give its path: `cat /home/user/sample.txt`

---

## 4. Output, Redirection and Pipes

`echo` only **prints** text. The operators below decide where output goes.

| Operator | What it does | Example |
|---|---|---|
| `echo` | Prints text to the screen | `echo "hello world"` |
| `>` | Sends output to a file. Creates the file if it doesn't exist, **overwrites** it if it does | `echo "tryhackme" > thm` |
| `>>` | Adds output to the **bottom** of a file, keeping what's already there | `echo "more" >> thm` |
| `\|` (pipe) | Sends the output of one **command** into another command | `ps aux \| grep ssh` |
| `&` | Runs a command in the background, so you get your terminal back | `sleep 60 &` |
| `&&` | Runs the second command **only if the first one succeeds** | `mkdir test && cd test` |
| `2>/dev/null` | Hides error messages (like "Permission denied") | `find / -name x 2>/dev/null` |
| `<` | Feeds a file **into** a command (the opposite of `>`) | `tr 'a-z' 'A-Z' < data.txt` |

**Remember:** `>` and `>>` send output to a **file**; `|` sends output to another **command**.

**Creating files with `cat`**
- `cat > file` : type content, then press `Ctrl+D` to save (overwrites)
- `cat >> file` : add more content to an existing file

---

## 5. Searching

### sort and uniq : find unique lines
```
sort data.txt | uniq -u
```
- `sort` puts identical lines next to each other
- `uniq -u` prints only the lines that appear **exactly once**
- `uniq` only compares neighbouring lines, so always `sort` first
- `uniq -c` counts how many times each line appears

### grep : search for text
`grep` prints the lines that contain a pattern. It only filters; it doesn't change the file.

```
grep "failed" access.log          # lines containing "failed"
grep -i "failed" access.log       # ignore upper/lower case
grep -n "failed" access.log       # show line numbers
grep -c "failed" access.log       # count matching lines
grep -v "failed" access.log       # lines that do NOT match
grep -r "password" /etc           # search inside all files in a folder
grep "failed" access.log > failed.txt   # save matches to a file
```

`grep` can also read from a pipe: `ps aux | grep ssh` filters the process list.

### strings : read text inside binary files
```
strings data.txt
strings data.txt | grep '=='
```
- `strings` prints only the human-readable text from a file, skipping the binary junk
- Pipe it into `grep` to find a specific pattern
- Use a tighter pattern (like `==` instead of `=`) to cut the noise

### find : search for files and directories
```
find / -type f -name notes.txt
```
- `/` : where to start searching (`.` means the current folder)
- `-type f` : regular files only
- `-name` : match the file name

**File types for `-type`:** `f` regular file, `d` directory, `l` symbolic link, `b` block device, `c` character device, `p` named pipe, `s` socket

**Searching by size and properties**
```
find . -type f -size 1033c ! -executable
```
- `-size 1033c` : exactly 1033 bytes
- `!` : means "not", so `! -executable` keeps files that are not executable
- `-readable` : only files you can read
- Several tests together: **all** must be true for a file to match

**`-size` units:** `c` bytes, `k` kilobytes, `M` megabytes, `G` gigabytes. Without a letter, `find` counts in 512-byte blocks, so `-size 1033` alone gives the wrong result.

**Where to start the search**
- `find /` searches the whole system
- `find .` searches only the current folder
- If you give no starting path, `find` uses the current folder, which is easy to forget

**Filtering by owner and group**
```
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```
- `-user <name>` : files owned by that user
- `-group <name>` : files belonging to that group
- Add `2>/dev/null` at the end to hide the "Permission denied" noise

### Other locators
- `locate <name>` : fast search of a file-name database (the database may be out of date until you run `sudo updatedb`)
- `which <command>` : shows the exact path of a command
- `whereis <command>` : shows the binary, source and manual locations

---

## 6. Editing Text with sed

```
sed s/this/that/g sample.txt        # preview only: file is NOT changed
sed -i s/this/that/g sample.txt     # -i saves the changes to the file
```
- `s` : substitute
- `this` : the text to search for
- `that` : the replacement
- `g` : replace **every** match on a line, not just the first

---

## 7. Permissions

- `ls -l` shows permissions. An `x` in the permission string means the file is executable.
- `file <name>` tells you whether a file is plain text or something else.

- If you get "Permission denied", check `ls -l`. The owner and group columns show who is allowed in. Another user's home directory is usually private to that user.
---

## 8. Processes

```
ps aux | grep <name>
```
- `ps` : process status
- `aux` : show all processes in a detailed, readable format
- `| grep <name>` : filter the list down to one program

---

## 9. Packages

`apt` and `apt-get` do mostly the same thing; `apt` is the newer, friendlier version. Most of these need `sudo`.

| Command | What it does |
|---|---|
| `apt update` | Refreshes the list of available packages (does **not** upgrade anything) |
| `apt upgrade` | Upgrades installed packages |
| `apt install <package>` | Installs a package |
| `apt remove <package>` | Removes a package |
| `apt purge <package>` | Removes a package **and** its config files |
| `apt autoremove` | Removes packages that are no longer needed |
| `apt-cache search <term>` | Searches for a package |
| `apt-cache show <package>` | Shows details about a package |

---

## 10. Networking

| Command | What it does |
|---|---|
| `ip addr show` | Shows network interfaces and IP addresses (modern) |
| `ifconfig` | Same idea, older tool |
| `hostname -I` | Prints just your IP address |
| `iwconfig` | Shows wireless interface info |

- `eth0` is the **name of the network interface**. Your IP address is the number next to `inet` underneath it.
- Changing an IP address needs `sudo` and does not survive a reboot:
  `sudo ifconfig eth0 <ip> netmask 255.255.0.0 broadcast <broadcast-address>`

---

## Encoding and Decoding

**Base64**
```
base64 -d data.txt
```
- `-d` decodes Base64 text
- Base64 is an **encoding, not encryption**: no key is needed to reverse it
- Clues: a string of letters and numbers, often ending in `=` or `==`
- SOC use: attackers hide commands in Base64, so analysts decode them

**ROT13 (shift every letter by 13)**
```
echo "hello" | tr 'a-zA-Z' 'n-za-mN-ZA-M'
```
- Prints `uryyb`. Running it again returns `hello`.
- The second list is the alphabet starting at `n` and wrapping round to `a-m`, then the same for uppercase
- `tr` swaps each character in the first list for the character in the same position in the second list
- Numbers and punctuation pass through unchanged


## SSH with Keys: Gotchas

- `openssl s_client`, when typed into interactively, treats a line starting with certain letters (`R`, `Q`, `k`, `K`, and a few others) as a **special command**, not data — so a password or input starting with one of these letters can get silently intercepted instead of sent
- **Fix:** pipe the input instead of typing it directly:
  ```
  echo "mydata" | openssl s_client -connect host:port -quiet
  ```
- A pasted SSH private key can pick up hidden `\r` characters (carriage returns), breaking it even though it looks correct when printed
- **Fix:** strip them before using the key:
  ```
  tr -d '\r' < keyfile > keyfile_clean
  chmod 600 keyfile_clean
  ```
- SSH from inside the Bandit server to `bandit.labs.overthewire.org` is blocked as "localhost." Copy the key to your own machine first with `scp -P 2220 user@host:path .`, then run `ssh` from your machine


## Compressed Files and Archives

Unwrap one layer at a time and check the result with `file` each time.

| `file` says | What to do |
|---|---|
| ASCII text (a hexdump) | `xxd -r hexdump.txt > output.bin` turns it back into binary |
| gzip compressed data | rename to `.gz`, then `gzip -d name.gz` |
| bzip2 compressed data | rename to `.bz2`, then `bzip2 -d name.bz2` |
| POSIX tar archive | `tar -xf name` (the extension doesn't matter) |
| ASCII text with readable content | you've reached the end |

**Notes**
- `gzip` and `bzip2` refuse to work unless the file ends in `.gz` or `.bz2`, so rename first with `mv`.
- `gzip -d` and `bzip2 -d` just drop the extension from the name, so `new.gz` becomes `new`.
- `tar -xf` creates new files with the names stored inside the archive. `x` means extract and `f` means "the file is next".
- `tar -tf name` lists what's inside without extracting.
- The loop: `file`, unwrap with the matching tool, then `file` again.
- **SOC use:** malicious files are often hidden under several layers of encoding and compression, and this is how an analyst peels them apart.


## Comparing Files

```
diff -u file_old file_new
```
- `-u` gives unified format: `-` for removed lines, `+` for added lines
- Useful for spotting exactly what changed between two versions of a file (configs, password lists, logs)


## Running a Single Remote Command over SSH

```
ssh user@host 'command'
```
- Runs just that one command on the remote machine and returns its output, without opening a full interactive shell
- Useful when a normal login isn't available or immediately exits, or when scripting repeated remote tasks


## SUID Binaries and Privilege Escalation

```
ls -l
-rwsr-x--- 1 owner group  size  date  program
```
- The `s` in place of `x` in the owner's permission bits (`rws` instead of `rwx`) marks a file as **SUID** (Set User ID)
- A SUID binary runs with the **permissions of its owner**, not the person executing it
- Example: a SUID program owned by `bandit20`, run by `bandit19`, executes as `bandit20` — so `whoami` inside it prints `bandit20`
- **Security relevance:** a SUID program that lets you run arbitrary commands is a classic privilege-escalation risk; real SUID programs should only ever do one narrow, controlled task


## Cron Jobs

Scheduled tasks are defined in files under `/etc/cron.d/` (and other cron locations). Each line has a schedule, a user to run as, and a command:

```
@reboot <user> <command>       # runs once, at system startup
* * * * * <user> <command>     # runs every minute (five fields: minute hour day month weekday)
```

- A single file can contain multiple lines with different schedules — check all of them, not just the first.
- The script runs **as the user specified in the cron line**, regardless of who reads or inspects the script file.
- If a script's behaviour depends on `whoami` or similar, its output will differ depending on which user the cron job actually runs it as — to predict that output for another user, substitute their username into the same logic manually rather than running it under your own account.

**Security relevance:** a cron job run as a privileged user that writes sensitive output (like a password) to a loosely-permissioned file (e.g. `644` in `/tmp`) can leak that data to any user on the system.

- Cron runs a script as the user in the config line, so the script's file and any folders it writes to must be accessible to that user
- To get a script to run as another user, put it where that user's cron job looks, and make sure its permissions let that user read and run it

  
## Running Two Things at Once (tmux)

Some tasks need two terminal sessions active simultaneously (e.g. one program listening, another connecting to it) within a single SSH connection.

```
tmux                  # start a new tmux session
Ctrl+b then %         # split the window vertically into two panes
Ctrl+b then arrow key # move between panes
```

Each pane acts like its own terminal, so one can run a listener (`nc -l -p <port>`) while the other runs a second command that connects to it.

**Related `nc` note:** `nc -l -p <port>` starts a listener on that port. "Address already in use" means another service already holds it — pick a different port number.


## Shell Scripts

A shell script is a text file of commands, run with bash.

```
#!/bin/bash
cat /etc/somefile > /tmp/output.txt
```

- The first line, `#!/bin/bash`, tells the system to run the file with bash
- Make it executable before running: `chmod +x script.sh`
- Run it by its path: `./script.sh`
- Cron can run scripts on a schedule, under whatever user the cron line names


## File Permissions with chmod

`ls -l` shows permissions as a 10-character string, like `-rw-r--r--`:
- First character: file type (`-` for file, `d` for directory)
- Then three groups of three: owner, group, others
- Each group is read (`r`), write (`w`), execute (`x`), or `-` for none

`chmod` takes a three-digit number, one digit each for owner, group, and others. Each digit is a sum:

| Digit | Meaning |
|---|---|
| 0 | none (`---`) |
| 4 | read (`r--`) |
| 5 | read and execute (`r-x`) |
| 6 | read and write (`rw-`) |
| 7 | read, write and execute (`rwx`) |

Examples:
```
chmod 600 file.txt     # owner read/write only
chmod 605 file.sh      # others can read and execute
chmod 773 folder       # others can write and enter the folder
```

**Key point:** a user who doesn't own a file is "others" for that file, so the last digit is the one that matters for them.

**Checking your work:** run `ls -l` after every `chmod` and read the last three letters.


## Port Scanning and Testing a Service

```
nmap -p 31000-32000 localhost     # scan a range of ports
nc -N localhost <port>            # connect, send input, close after the reply
```

- `-p` sets which ports to scan. `-PS` is a different flag, a host discovery probe, and won't scan a port range.
- `nc -N` closes the connection once the server has replied, so each attempt gets a fresh connection.
- Test a service by hand with a single input before automating anything.
- To send one line into a port without typing it, use `echo "text" | nc localhost <port>`.


## for Loops

```
for item in <list>; do
    <commands using $item>
done
```

- The list can be written out (`0 1 2`) or produced by a command: `$(seq -w 0 9999)` gives four-digit numbers with leading zeros
- `$item` holds the current value on each pass
- Build a loop in stages: test one value by hand, then a few values in the loop, then the full list
- Filter the output with `grep -v`, and use `-e` to hide more than one pattern:
  ```
  ... | grep -v -e Wrong -e "banner text"
  ```


## Restricted Shells and Escaping Them

- A user's login shell is the last field of their entry in `/etc/passwd`
- Look at the program named there. If it's a script, read it to see what it runs
- A restricted shell may be a pager (`more`, `less`) or a script that exits after one task. The session closes when that program exits
- Shrink the terminal window so a pager stops at `--More--` and stays open
- Pagers can run commands or open an editor. From `more` or `less`, `!command` runs a shell command, and `v` opens the file in `vi`
- Inside `vi`, press `Esc`, then `:set shell=/bin/bash` followed by `:shell` to open a normal shell
- **Security relevance:** a restricted shell is only as strong as the programs it can reach. An editor or pager that can start a shell defeats the restriction


## Git Basics and Remote Repositories

### Cloning

```
git clone <url>                       # copy a repo from a remote into a new folder
git clone <url> <foldername>          # copy it into a folder with a name you choose
```

**SSH URLs with a custom port:** the port goes between the hostname and the path, not at the end.
```
ssh://user@host:2220/path/to/repo     # correct
ssh://user@host/path/to/repo:2220     # wrong, git reads :2220 as part of the path
```

### Checking the repo

```
git status                            # what's changed, staged, or untracked
git log                               # commits on the branch you have checked out
git log --all --oneline               # commits on every branch, one line each
git branch                            # local branches
git branch -a                         # local and remote branches
git tag                               # list all tags
git show <hash>                       # show one commit: message and changes
git show <tag-name>                   # show the commit or object a tag points to
git show <hash>:<file>                # show one file as it was at that commit
```

**Hidden history:** a secret removed from the latest version can still be in an older commit, another branch, or a tag. Check all of those, not only `master`.

### Viewing and checking out other branches

```
git checkout <branch>                 # switch to a branch
git checkout -b <new> origin/<branch> # create a local branch that tracks a remote one
```

### Ignoring files

`.gitignore` lists patterns git should skip:
```
*.txt            # ignore every .txt file
```

```
git add <file>        # refused if an ignore rule matches
git add -f <file>     # force-add an ignored file
```

### Committing and pushing

```
git config user.name "<name>"         # set your name for commits
git config user.email "<email>"       # set your email for commits
git add <file>                        # stage a change
git commit -m "message"               # save staged changes as a commit
git push origin <branch>              # send commits to the remote branch
```

A push can be rejected by a server-side check. The reply still shows the server's output, which can include useful messages.

### Common mistakes
- Using a folder name that already exists on your machine, which can cause confusion
- Typos in the command name, such as `congif`, which git rejects with a suggestion
- Thinking the latest file is the whole story: check the history


## Reading man pages

Usage lines in `man` use a special notation. You don't type the symbols themselves:

| Symbol | Meaning | Example |
|---|---|---|
| `[ ]` | Optional | `uniq [OPTION] [FILE]` |
| `a \| b` | Choose one | `[-u\|--unique]` means type `-u` or `--unique` |
| `<name>` | Replace with your own value | `grep <pattern> <file>` |

So `uniq [-u|--unique]` is typed as `uniq -u`, with no brackets.


## Why this matters for a SOC analyst

- **Logs live in `/var/log`.** `grep`, `head`, `tail` and `find` are how you search them quickly.
- **`grep` + `>`** lets you filter logs and save the results as evidence.
- **`ps aux | grep`** helps you spot suspicious running processes.
- **`file`** shows what a file really is, whatever its name says. Attackers sometimes rename malicious files to look harmless.
