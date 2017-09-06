Same rules as Linux part. So look there before. 

Compiling sendmidi gives some errors. I changed every "march=" to "march=armv6" and every "mtune=" to "mtune=arm6". 
This did the trick for me to compile sendmidi. These words are about 3 times in the Makefile.
