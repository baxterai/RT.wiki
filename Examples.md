OpenRT Usage Instructions
=================================

* Install all necessary [[Dependencies]] for OpenRT
* Download and extract the OpenRT binary for your platform (Linux / Windows) (or alternatively, download the OpenRT source and compile your own executable)
* Place all ASCII files from the OpenRT binary/source archive's "dependencies" folder (including the OpenRT rules.xml file if existent) in your working folder (e.g. folder containing OpenRT.exe)
* Execute the program based upon the command line requirements

OpenRT Usage Example(s)
=================================

The OpenRT "examples" archive contains prominent examples of OpenRT usage (along with respective input files);

* [OpenRTexampleInput.zip](https://sourceforge.net/projects/openann/files/examples/OpenRTexampleInput.zip) - OpenRT Examples

e.g. 

	./OpenRT.exe -ildr 3Dscene.ldr -iotal 3Dscene.tal -oppm 3Dscene.ppm



OpenRT Formal Usage 
=================================

	Usage:  OpenRT.exe [options]

	where options are any of the following

	-lighting [int]   : lighting type (0 = basic, 2 = ambient diffuse specular) (def: 2)

	-oppm [string]    : .ppm output filename (def: 3Dscene.ppm)

	-iotal [string]   : .tal intermediary input/output filename (def: 3Dscene.tal)

	-ildr [string]    : .ldr input filename (def: 3Dscene.ldr)
	-width [int]      : image width in pixels (def: 320)
	-height [int]     : image height in pixels (def: 200)
	-vieweyex [float] : viewport position of eye x (def: 20)
	-vieweyey [float] : viewport position of eye y (def: 20)
	-vieweyez [float] : viewport position of eye z (def: 20)
	-viewatx [float]  : viewport position of object x (def: 0)
	-viewaty [float]  : viewport position of object y (def: 0)
	-viewatz [float]  : viewport position of object z (def: 0)
	-viewupx [float]  : viewport vertical orientation of eye x (def: 0)
	-viewupy [float]  : viewport vertical orientation of eye y (def: 0)
	-viewupz [float]  : viewport vertical orientation of eye z (def: 100)
	-viewfocal [float]: viewport focal distance (def: 4)
	-viewsizew [float]: viewport width (def: 4)
	-viewsizeh [float]: viewport height (def: 3)

	-lightx [float]   : position of light point source x (def: 20)
	-lighty [float]   : position of light point source y (def: -10)
	-lightz [float]   : position of light point source z (def: 20)
	-lightcol [string]: light point source colour (def: white)

	-workingfolder [string] : working directory name for input files (def: same as exe)
	-exefolder [string]     : exe directory name for executables; OpenRT.exe (def: same as exe)
	-tempfolder [string]    : temp directory name for temporary and output files (def: same as exe)

	-version          : print version

	The program performs raytracing of the given vector graphics file (.ldr or .tal),
	and produces a .ppm output file of the rendered scene.
