#1 Purpose and Scope

## What is it all about?
The UTZmachine brings party guests together by creating music in cooperation. It rejects the common performance hierarchy of demonstration workers and consumers by disposing control to the audience.

## Who cares?
[Krachtigall](http://krachtigall.blogsport.de/) as a party collective strives to find new ways of providing sound aside existing capitalist commercialization.

## What is realized and what is in scope?
There are buttons on several different boxes wich trigger the play-back of an assigned sample. The UTZmachine can be directly connected to a PA-system.

Focus lies on the development of interfaces for sound creation and algorithms for sound generation. The actual play-back of the generated sound will be handled sketchy.

#2 Roles and Goals

**[[User]]**: Performs live music with other users.

**[[Maintainer]]**: Sets up the UTZmachine in locality and resolves ongoing errors and misbehavior.

**[[Developer]]**: Develops the hard- and software and searches for new ways of interfacing and sound creation.

**[[Sounddesigner]]**: Tunes software system for wicked sounds.

#3 Technology Used

The software is written for Arduino and Raspberry Pi2 in combination with a PureData patch.

## Interfaces

The UTZ-machine provides a two channel mono-line output to be connected to a PA-system.

An ethernet connection has to be provided for 
A SFTP-Server has to be provided over an ethernet connection to enable file-exchange.

A standard 3 pin power connection cable is required for providing the power of maximum 10 Watt.