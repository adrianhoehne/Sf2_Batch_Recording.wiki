Here are some problems I ran into with debian

Binary from [SendMIDI](https://github.com/gbevin/sendmidi) didn´t work. To compile from source I needed to install these packages:

- libasound2-dev
- libcurl4-gnutls-dev
- pkg-config

then go into the builds to the makefile and do "make"
