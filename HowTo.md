This page describes HowTos on various topics

## Directory Structure
--roman_calculator   //Root Directory
----build            //Build Directory
------lib            //Libroman_calculator.so located here
------tests          //Check test program executable located here
----srcs             //Library sources
----tests            //Check Test program sources

## How To: Build
The build is done using GNU Make through makefiles. 
The built files and the library will be available within "build" and "build/lib" directories respectively. Please look at the directory structure for more information
To commence the build, start with the root directory and follow the instructions below
1. Build everything and run tests and code coverage
> make all check coverage

2. Build library and run tests
> make all check

3. Clean the build
> make clean


