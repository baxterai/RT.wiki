Dependencies Introduction
=================================

The source for OpenRT is written in ISO C++, some of which may require ISO/IEC 14882:2011 (C++11).


OpenRT Compilation
=================================

Compile OpenRT.exe

	(Linux Only)
	open SHAREDglobalDefs.h,
		ensure #define LINUX is added
		ensure only #define COMPILE_RT is uncommented
	copy makefile.RT makefile
	./clear.bat (rm *.o)
	make / compileRT.bat

	(Windows Only)
	open SHAREDglobalDefs.h
		ensure #define LINUX is commented out
		ensure only #define COMPILE_RT is uncommented
	Open RT.sln
	Build All

*Important preprocessor definitions to consider before compilation;*

	#define LINUX		
	
 
