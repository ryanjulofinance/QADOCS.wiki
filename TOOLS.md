SHELL
=====
Simply put, the shell is a program that takes commands from the keyboard and gives them to the operating system to perform. In the old days, it was the only user interface available on a Unix-like system such as Linux. Nowadays, we have graphical user interfaces (GUIs) in addition to command line interfaces (CLIs) such as the shell.

On most Linux systems a program called bash (which stands for Bourne Again SHell, an enhanced version of the original Unix shell program, sh, written by Steve Bourne) acts as the shell program. Besides bash, there are other shell programs that can be installed in a Linux system. These include: ksh, tcsh and zsh.

This Wiki will include the basic **Shell** command and Installation of **Zsh**.

Shell Command
-------------
##### Files and Directories

These commands allow you to create directories and handle files.
Here is a summary of some of the commands available. For more details refer to the manual page of each command. You can see these on-line by using the man command. Just type man followed by the name of the command you want to see.

![image](https://user-images.githubusercontent.com/52643844/76062482-5e5d1080-5fb8-11ea-9ea1-1308dcfc3327.png)

##### File Editors

Editors are used to create and amend files.

![image](https://user-images.githubusercontent.com/52643844/76062642-a845f680-5fb8-11ea-843e-f5e1c99a9f04.png)

##### Manipulating data
The contents of files can be compared and altered with the following commands.

![image](https://user-images.githubusercontent.com/52643844/76062766-f22edc80-5fb8-11ea-9c2f-e5dea4350ae3.png)

##### Compressed files
Files may be compressed to save space. Compressed files can be created and examined.

![image](https://user-images.githubusercontent.com/52643844/76062835-14285f00-5fb9-11ea-8bc8-5d0f1803ce4b.png)

##### Status
These commands list or alter information about the system.

![image](https://user-images.githubusercontent.com/52643844/76062968-5356b000-5fb9-11ea-95f1-4b94af49f030.png)

##### Networking
These commands are used to send and receive files from Campus Linux hosts and from other hosts on JIPS and the Internet, that permit such connections, around the world.

![image](https://user-images.githubusercontent.com/52643844/76063061-80a35e00-5fb9-11ea-9eb5-1c3fe933c45b.png)



####

[List of shell command](https://docs.cs.cf.ac.uk/notes/linux-shell-commands/)


Zsh
---
##### What is Zsh? 

ZSH, also called the Z shell, is an extended version of the Bourne Shell (sh), with plenty of new features, and support for plugins and themes. Since it’s based on the same shell as Bash, ZSH has many of the same features, and switching over is a breeze.

##### Why use Zsh?

ZSH has too many features to list here, some just minor improvements to Bash, but here are some of the major ones:

Automatic cd: Just type the name of the directory
Recursive path expansion: For example “/u/lo/b” expands to “/usr/local/bin”
Spelling correction and approximate completion: If you make a minor mistake typing a directory name, ZSH will fix it for you
Plugin and theme support: ZSH includes many different plugin frameworks
Plugin and theme support is probably the coolest feature of ZSH and is what we’ll focus on here.

##### Installation

[Installing ZSH in Windows](https://gist.github.com/derhuerst/12a1558a4b408b3b2b6e#file-windows-md) - How to install ZSH in Windows

[Installing ZSH in Linux ](https://gist.github.com/derhuerst/12a1558a4b408b3b2b6e#file-linux-md) - How to install ZSH in Linux

[Installing in Mac OS](https://gist.github.com/derhuerst/12a1558a4b408b3b2b6e#file-mac-md
) - How to install ZSH in Mac OS



