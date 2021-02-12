# PureLine

A simple but powerful [Powerline](https://github.com/Lokaltog/vim-powerline) style prompt for the Bash shell written in Bash script. Providing you with information right on the commandline.

Pureline was inspired by [Bash-Powerline-Shell](https://github.com/abhijitvalluri/bash-powerline-shell) and is designed to make configuration easy, using either full 256 color or just the basic terminal colors - allowing colors to be set by the terminal (eg Xresources or profiles).

## Features

* Extensible and feature rich written in bash script. Pureline uses bash script v4 and needs no other external dependencies. Just download and source the script to get going. You can extend the features for personal use or contributing to PureLine.
* Configuration and custom color schemes are all done with bash script and easy to follow examples are included.

## Segments

PureLine comes fully loaded with segments for:

* Built-in segments
    * Time: shows the current time
    * User: can show user name, host or ip information
    * Path: shows the current working directory, either current directory, full path or trimmed
    * Background Jobs: Shows the number of background jobs running
    * Read-only: indicates if you are in a read only directory
    * Return code: shows the result of last command
    * Newline: lets you customize and split your prompt across multiple lines
    * Prompt: command prompt indicating normal user or root
* External Segments
    * AWS Profile: Show the current AWS profile name
    * Battery: Battery level indicator
    * Conda Env:Show the current Python Conda environment name
    * Duration: The time taken for the last command executed
    * Git: Show the current git repository, branch and status
    * Kubernetes: Show the kubernetes context/namespace
    * Screen Session: Show the current screen session name
    * SSH: Indicate when in an ssh session and optionally show host or ip
    * Virtual Env: Show the current python env environment name
  
  Some segments are built-in to PureLine and others are provided as plugins - but to use them you don't need to know which. Just fire up PureLine with your config and your good to go.

## Screenshots

![Default Install](https://user-images.githubusercontent.com/10662234/107645912-40406b80-6c71-11eb-9af3-74bf3784e089.png)

![Duration and Git segments](https://user-images.githubusercontent.com/10662234/107648912-cc07c700-6c74-11eb-86a0-81e0ad3c41cd.png)

![Battery and Git segments](https://user-images.githubusercontent.com/10662234/107645915-40406b80-6c71-11eb-86f8-a73e71b4ebd3.png)

![Time and Python Env segment](https://user-images.githubusercontent.com/10662234/107645917-40d90200-6c71-11eb-9c14-073704c4d8ad.png)

![Jobs and Prompts segment](https://user-images.githubusercontent.com/10662234/107645920-40d90200-6c71-11eb-9531-c35e29565b9b.png)

![SSH segment](https://user-images.githubusercontent.com/10662234/107646021-62d28480-6c71-11eb-8b2f-d8a144dbdf1a.png)

[<< __Pureline__](Home#Powerline)  |  [__Installation >>__](Installation)