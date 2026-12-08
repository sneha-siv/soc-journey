# Hashcat Writeup

> **Lab setup:** All hashes below were generated from passwords I created myself for this exercise (e.g. "password123", "zaq123", "maria123"), converted to their hash form for demonstration, and cracked using a wordlist in an isolated Kali Linux VM. No real or third-party credentials were used. Full screenshots are in the accompanying PDF. Originally written in 2023; hashcat's options and performance have evolved since, so check `hashcat -h` on your installed version for the current syntax.

## What is Hashcat?

Hashcat is a password recovery (cracking) tool used by security professionals and penetration testers to assess password strength by attempting to crack password hashes using various attack methods.

Hashing is a one-way mathematical function: it generates a fixed alphanumeric string from an input (like a password), and unlike encryption, there's no key to reverse it directly. Hashcat works around this by using precomputed dictionaries, rainbow tables, and brute-force approaches to efficiently guess and verify passwords against their hashes.

Common use cases:
- Recovering lost passwords
- Testing the security of password-protected systems
- Auditing the strength of user passwords

Hashcat supports CPUs as well as GPUs, and its GPU parallel-processing support is what makes it especially fast compared to CPU-only tools. It runs on Windows, Linux and macOS. Developed by Jens "atom" Steube.

Repo: https://github.com/hashcat/hashcat

## Features

- Free and fully open source
- Supports 300+ hashing algorithms (MD5, SHA1, SHA256, bcrypt, and many more)
- Supports cracking multiple hashes in parallel
- Built-in benchmarking system

## Installation

Pre-installed on Kali and Parrot OS.

Ubuntu/Debian:
```
apt install hashcat
```

macOS (via Homebrew):
```
brew install hashcat
```

## Key options

```
hashcat -h
```
The two options used most often:
- `-m` : specifies the hash type (mode)
- `-a` : specifies the attack mode

Hashcat also uses **rules** applied to a wordlist (dictionary file) of common passwords/phrases, trying each word as a candidate password. Kali includes several wordlists by default; the one used throughout this writeup is `rockyou.txt`, a well-known list of roughly 14 million passwords, found at:
```
/usr/share/wordlists/
```

## Straight (dictionary) attack

The default and fastest method for simple passwords. Tries each word in the wordlist directly against the hash.

```
hashcat -m 0 -a 0 /home/ruth/target_hashes.txt /usr/share/wordlists/rockyou.txt.gz
```
- `-m 0` : MD5 hash type
- `-a 0` : straight attack

View cracked results with `--show`:
```
hashcat -m 0 -a 0 /home/ruth/target_hashes.txt /usr/share/wordlists/rockyou.txt.gz --show
```

The same approach works for other hash types by changing `-m`, e.g. `-m 100` for SHA1.

## Combination attack

Used for passwords made of two words joined together (e.g. "lovelysunshine"). Takes two wordlists and tries combinations of entries from each as a single candidate password.

```
hashcat -m 0 -a 1 /home/ruth/target_hashes.txt /usr/share/wordlists/rockyou.txt.gz /usr/share/wordlists/rockyou.txt.gz
```
- `-a 1` : combination attack

Here the same wordlist is used for both the left and right side, so hashcat tries combinations of entries drawn from that one list.

## Mask attack

Similar to brute-force, but narrows the character set tried at each position based on known or assumed structure (e.g. "lowercase word, then 3 digits" instead of every possible character).

Hashcat's built-in charsets:
| Symbol | Characters |
|---|---|
| `?l` | a-z |
| `?u` | A-Z |
| `?d` | 0-9 |
| `?h` | 0-9a-f |
| `?H` | 0-9A-F |
| `?s` | special characters |
| `?a` | all of the above |

Custom charsets are defined with `-1`, `-2`, `-3`, etc., then referenced in the mask:
```
hashcat -m 0 -a 3 -1 ?l -2 ?l?u?d -3 ?d /home/ruth/target_hashes.txt ?1?2?2?3?3?3
```
This example assumes: first character lowercase, next two characters any case/digit, last three characters digits — matching something like `zaq123`.

The `--increment` flag tries all password lengths up to the mask's length, instead of only the exact length specified:
```
hashcat -m 0 -a 3 -1 ?l -2 ?l?u?d -3 ?d /home/ruth/target_hashes.txt ?1?2?2?2?2?3?3?3 --increment
```
This takes considerably longer since it checks every length from 1 up to the mask's length, but is more thorough when the exact password length isn't known.

## Rule-based attack

Applies pattern rules to an existing wordlist to generate new password variants on the fly, instead of manually adding every variant to the wordlist.

Example custom rule file:
```
:        # try the original word unmodified
l        # lowercase
u        # uppercase
c        # capitalise first letter
$1       # append '1'
$1 $2 $3 # append '123'
sa@      # substitute 'a' with '@'
sa4      # substitute 'a' with '4'
se3      # substitute 'e' with '3'
sl1      # substitute 'l' with '1'
```

Hashcat also ships default rule files at:
```
/usr/share/hashcat/rules/
```

Running a rule-based attack, with debug output to see which rule cracked each password:
```
hashcat -m 0 /home/ruth/target_hashes.txt /usr/share/wordlists/rockyou.txt.gz -r rules --debug-mode=1 --debug-file=matched.rule
```
- `-r rules` : path to the rule file
- `--debug-mode=1` : records which rule was used for each successful crack
- `--debug-file=matched.rule` : output file storing the matched rules

This is useful for understanding which transformation (case change, digit appended, substitution, etc.) actually matched real passwords, which helps refine future wordlists and rules.

## Conclusion

This covered hashcat's core attack modes: straight (dictionary), combination, mask (constrained brute-force), and rule-based. Together these cover most practical password-cracking scenarios, from simple reused passwords to more structured ones following common human patterns. As with all these tools, this is intended for auditing password strength and recovering lost credentials on systems you own or are authorised to test.
