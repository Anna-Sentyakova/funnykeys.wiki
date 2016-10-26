# Introduction

Every child is very interested to work with computer like parents.

# Descriotion

Every letter on the keyboard matches to several pictures with things whose names begin with this letter. Child presses on the key and sees some picture (there is no sounds in the application, so parents should talk with baby in the process of game).

Features of the game: * crossplatform, * full screen mode (for Linux only: press F11 to switch between full screen and maximized window modes), * keyboard and mouse input is grabbed fully on Linux and almost fully on Windows (in order to babies can't do something wrong on the parents' computer).

# How to exit from the game

You should type "exit" (register doesn't matter) to quit from the application.

# How to add new picture

You should put it into alphabet\name_of_letter directory, where name_of_letter is the first letter of the thing represented on your new picture. And name_of_letter is the corresponding key on the keyboard.

# Requirements for Windows

Download funnykeys.zip, extract files from it. Run funnykeys.exe. For it's correct work you shouldn't delete these 10 files: 1. platforms/qminimal.dll, 1. platforms/qwindows.dll, 1. icudt49.dll, 1. icuin49.dll, 1. icuuc49.dll, 1. libEGL.dll, 1. libGLESv2.dll, 1. Qt5Core.dll, 1. Qt5Gui.dll, 1. Qt5Widgets.dll.

# Problems

But some problems appear both under Windows and under Linux. And there is no simple solution satisfying both operating systems.

## Linux

On my computer it works perfectly. My child play with it and can't do something unwanted for me on my system. (But there is strange bug on Ubuntu installed under VirtualBox on Windows: switching between window modes doesn't work correctly. But this bug has no effect on application in whole. If this bug appears on your computer, your child can't do destructive actions on your system.)

## Windows

Can't nothing to do with the Start button on Windows. Taskbar appears anyway (in this case keyboard and mouse input isn't grabbed by the game). But it hides if you click on the application window.

# Supported languages

There is a version for Russians only =\ (But if you want and have some experience in programming, you can do the same for your native language.)

# Build and test information

The application was tested under Ubuntu 12.04 and Qt4.8, under Windows 7 and Qt5.0.

# Thanks to

Pictures got from here - http://allforchildren.ru.

Download Qt framework from here - http://qt.digia.com/.

(c) 2010 Sentyakova Anna