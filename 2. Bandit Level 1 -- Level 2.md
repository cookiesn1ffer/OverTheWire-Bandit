Bandit Level 1 --> Level 2
     Log in to level 1 with the command 'ssh bandit1@bandit.labs.overthewire.org -p 2220' and the password that we found. The password for the next level is stored in a file called - located in the home directory
     
Commands you may need to solve this level:-
     ls, cd, cat, file, du, find

Steps:-
     1. We first list the files in the directory by using 'ls'
     2. We see a file name '-'
     3. In Linux, a standalone dash (-) is a special argument that tells commands like cat to read from standard input (stdin) instead of looking for a file named '-'
     4. We use 'cat ./-'
     5. PK8fYLZg2hnHSz83plBL1iEPKdD3QToB
