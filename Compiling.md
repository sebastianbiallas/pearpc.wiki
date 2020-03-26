## Compiling on Linux
### On Ubuntu based system
At first you will need GCC and G++ compiler you will need also build-essential and Autoconf Automake and libxext-dev if needed.
```
sudo apt-get install gcc g++
sudo apt-get install autoconf automake
sudo apt-get install build-essential
sudo apt-get install libxext-dev
```
Install Lex and Yacc

`sudo apt-get install byacc flex`

After installing type following commands 
```
./autogen.sh
./configure
make
```
If no error occurs you will get **ppc** binary in src directory 

## Compiling on OS X
### On El Capitan 10.11

If you haven't already, install [XQuartz](http://www.xquartz.org).

In Terminal, run the following commands:
```
./autogen.sh
./configure
make
```