# PureLine
<div style="text-align:center"><img src="https://github.com/chris-marsh/pureline/wiki/images/logo.png" /></div>

A simple but powerful [Powerline](https://github.com/Lokaltog/vim-powerline) style prompt for the Bash shell written in Bash script. Providing you with information right on the commandline.

Pureline was inspired by [Bash-Powerline-Shell](https://github.com/abhijitvalluri/bash-powerline-shell) and is designed to make configuration easy, using either full 256 color or just the basic terminal colors - allowing colors to be set by the terminal (eg Xresources or profiles).

## Features

* Extensible and feature rich written in bash script. Pureline uses bash script v4 and needs no other external dependencies. Just download and source the script to get going. You can extend the features for personal use or contributing to PureLine.
* Configuration and custom color schemes are all done with bash script and easy to follow examples are included.

## Segments

PureLine comes fully loaded with segments for:

* Built-in segments
    * [Time](Segments#Time): shows the current time
    * [User](Segments#User): can show user name, host or ip information
    * [Path](Segments#Path): shows the current working directory, either current directory, full path or trimmed
    * [Background Jobs](Segments#Background-Jobs): Shows the number of background jobs running
    * [Read-only](Segments#Read-only): indicates if you are in a read only directory
    * [Return code](Segments#Return-Code): shows the result of last command
    * [Newline](Segments#Newline): lets you customize and split your prompt across multiple lines
    * [Prompt](Segments#Prompt): command prompt indicating normal user or root
* External Segments
    * [Battery](Segments#Battery): Battery level indicator
    * [Duration](Segments#Duration): The time taken for the last command executed
    * [Git](Segments#Git): Show the current git repository, branch and status
    * [SSH](Segments#SSH): Indicate when in an ssh session and optionally show host or ip
    * [Screen Session](Segments#Screen-Session): Show the current screen session name
    * [Python Virtual Env](Segments#Python-Virtual-Env): Show the current python env environment name
    * [Python Conda Env](Segments#Python-Conda-Env):Show the current Python Conda environment name
    * [Kubernetes](Segments#Kubernetes): Show the kubernetes context/namespace
    * [AWS Profile](Segments#AWS-Profile): Show the current AWS profile name
  
  Some segments are built-in to PureLine and others are provided as plugins - but to use them you don't need to know which. Just fire up PureLine with your config and your good to go.

## Screenshots

![Basic Prompt](./images/screen1.png)

![Duration and Git segments](./images/screen7.png)

![Battery and Git segments](./images/screen2.png)

![Time and Python Env segment](./images/screen3.png)

![Jobs and Prompts segment](./images/screen4.png)

![SSH segment](./images/screen6.png)

[<< __Pureline__](Home#Powerline)  |  [__Installation >>__](Installation)