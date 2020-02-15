# Flags
Description of the flags and examples of usage.

## --ns flag
Next to this flag, you need to provide the ID of a *screen* session in which Minecraft server is running.

For example, --ns 1337

This flag is needed to generate *stoper* and *starter* scripts, so use it every time when screen session ID was changed.

## --d flag
Next to this flag, you need to provide a number - how much time the Chest needs to wait before it stops the server. The default value of this flag is 30 seconds.

For example, --d 60 (program will wait 1 minute (60 seconds) before to stop the server)

## --max flag
Next to this flag, you need to provide a number - how much backup archives you want to save in your Google Drive.

For example, --max 5 (if a number of backup archives in your Google Drive will be high that 5, program will automatically start to delete archives until in folder will be left 5 archives [it start deleting process from the oldest archive]) 

The default value of the flag is 3.

## --f flag
Next to this flag, you need to provide a path to the folder with the files that you want to back up (for example, a folder of Minecraft server)

For example, --f ~/minecraft/server

This flag is needed to generate *packer* script, so use it every time when the path to your server's files was changed.

## --bf flag
Next to this flag, you need to provide an ID of the folder in Google Drive where you want program to upload backup archives.

For example, --bf 1CK_qrcch93HXvbG1NMfTExtZ9GhaJYm

**This flag is necessary every time where you start the program!**

## --test flag
Next to this flag, you need to provide word *true* if you want to make a back up once (for example for testing).

For example, --test true

## --h flag
Next to this flag, you need to provide an hour where you want the program to make a backup in 24-format.

For example, --h 00 (will wait for midnight to make a backup)

**This flag is necessary every time where you start the program! Also, you need to use --h and --m flags together!**

## --m flag
Next to this flag, you need to provide a minute where you want the program to make a backup in 24-format.

For example, --m 30

**This flag is necessary every time where you start the program! Also, you need to use --h and --m flags together!**
