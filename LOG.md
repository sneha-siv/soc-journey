# Learning Log

## Day 1
**- What I did:**
- I finished the Linux Fundamentals Part 1 Room on TryHackMe
  
**- What I learned:**
- I learned about using Linux and its basic commands such as whoami, pwd,ls, cd, cat,                         find, grep.
- I learned about using operators to run commands in combination such using '&' to keep the command running in background and '&&' to run the first command and then move to next once the first is successful. Then these operators to add text to files: '>' for overwriting the file and '>>' for adding to the bottom of the file.
   
**- What confused me:**
- I was confused with grep and echo.
- echo is used to print or outputs the texts entered such as echo "hello world" and the command can also be used to add texts to a new file: echo "tryhackme" > thm (a new file thm is created)
- i understood '>' creates the file and 'echo' is used to provide the output
- grep can also be used similarly but it need the text from an actual file in order to add it to a new file such as grep "tryhackme" file.txt >> thm (this will add the lines containing the specific text included to a file called thm.
- - echo "tryhackme" > thm        → writes the text into a file
- grep "tryhackme" file.txt > thm → searches file.txt, saves matching lines
