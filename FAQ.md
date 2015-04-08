# MIST FAQ

## Contents
1. [My image filename pattern does not work](#my-image-filename-pattern-does-not-work)
2. [MIST encountered an Out of Memory problem](#mist-encountered-an-out-of-memory-problem)
3. [What image types can MIST handle](#what-image-types-can-mist-handle)


***
###My image filename pattern does not work
The Filename Pattern is used to match specific image files within the Image Directory. The input images for a stitching experiment are named such that each image filename has two components, the portion of the image name that is the same as all of the other images in the stitching experiment, and the portion(s) of the image name that change between each image. The portion(s) of the image filenames that change across image files should consist only of numbers [0-9]. In other words, the images for the stitching experiment must be named identically, except for the numbering. An example of this is the image filenames "Img_pos0001.tif" and "Img_pos0002.tif" which have two components. The portion that is the same between the two images, "Img_pos" and ".tif". The portion that is different between the two images, the numbering, "0001" and "0002". Therefore the filename pattern needs to reflect this information and contain both the common portion and the variable portion. To accomplish this we adopt the ImageJ/Fiji notation of using curly braces "{" and "}" to denote a block of values that are replaced with numbers. The block "{ppp}", where the character "p" is a placeholder for a number digit, represents numbers from 000 to 999. Each letter between two curly braces is replaced with a digit between 0 and 9. For example, "{ppp}" matches any string with three number digits in a row, like "000" or "999" and everything in between. Alternatively, the filename pattern "Img_pos{ppp}.tif" represents "Img_pos000.tif" through "Img_pos999.tif".

There are two types of Filename Patterns, sequential and row-column. The sequential filename patterns contain a single block of digits denoted by curly brackets. The row-column filename pattern type has two blocks of digits denoted by curly brackets. All image filenames must be character-wise identical with the exception of the characters that are denoted with curly brackets. When interpreting the filename pattern the characters between the curly brackets are replaced with digits and then the curly brackets are deleted. For example, "Img_pos{pp}.tif" would match both "Img_pos00.tif" and "Img_pos99.tif".

For sequential filename patterns there is only one set of curly brackets "{}". This one block of numbering digits corresponds to the images position in the image grid. The special character "p" must be used with sequential filename patterns. Therefore, a valid sequential filename pattern must have a single "{p}" block with at least one "p" between the curly brackets. The image's position in the grid is completely specified by its number along with of four other parameters, the Grid Width, the Grid Height, the Starting Point, and the Direction. The number of "p" characters between the two curly brackets indicates how many digits exist in the filenames. For example, "Img_pos{pppp}.tif" uses four digits to indicate the images position. When MIST examines the filename pattern, the block of digits denoted using "p" will be interpreted as the sequential image index.

For row-column filename patterns there are two sets of curly brackets "{}" "{}". One "{}" block denotes the image's row index in the image grid and the special character "r" is used. The number of "r" characters indicates how many number digits exist in the filename. The other "{}" block denotes the image's column index in the image grid and the special character "c" is used. The number of "c" characters indicates how many number digits exist in the filename. For a valid row-column filename pattern there must be a "{r}" block with at least one "r" between the curly brackets and a "{c}" block with at least one "c" between the curly brackets. The number of "r" characters between the two curly brackets indicates how many digits exist in the filenames. For example, the filename pattern "Img_row{rr}_col{cc}_c01.tif" uses two digits for the row index and two digits for the column index.  When MIST examines the filename pattern the block of digits denoted using "r" will be interpreted as the row index and the block of digits denoted using "c" will be interpreted as the column index.

The usage of "{p}" or "{r}" and "{c}" must match the filename pattern type selected. If the filename pattern contains "{p}" sequential filename pattern type must be selected. If the filename pattern contains "{r}" and "{c}" row-column filename pattern type must be selected. If row-column filename pattern type is selected both "{r}" and "{c}" must exist in the filename pattern.

MIST can also handle stitching a series of independent 2D image grids. The use case for this is a time-lapse series of image grids, or a Z stack of image grids. No information is carried between image grids. The stitching produced by the first time-slice will not affect the second time-slice. The time-slices stitching is controlled by adding an addition set of curly braces to the filename pattern. The "{ttt}" special text represents time slice numbers between 000 and 999. If MIST encounters the special character "t" between curly braces while parsing the filename pattern it will create a stitching experiment with multiple independent time-slices. Setting the Timeslices field in the input tab of the MIST GUI controls which of the available time-slies will be stitched. Regardless of whether the independent 2D image grids that are specified using "{ttt}" are time slices or Z stack slices, the special character "t" must be used.


***
###MIST encountered an Out of Memory problem
Before delving into a discussion on how MIST performs memory management it is useful to know that there are basically four flavors (versions) of MIST. The selection of which version being run is done using the advanced options tab in the GUI. There is a Java version, an FFTW version, a CUDA version, and an Auto version. The Auto version first attempts to use the FFTW version if it can find the required native libraries, and defaults back to the Java version if not. The FFTW and CUDA versions are more memory intensive than the Java version. Therefore if you are having memory problems the first thing to try is switching to the slower, but more memory friendly Java MIST version. The FFTW and CUDA versions use 64bit computation whereas the Java version uses 32bit. Using 64bit computation trades higher memory requirements for numerical precision. The precision difference between the 64bit version (FFTW and CUDA) and the 32bit version (Java) might not affect the stitching results. The developers are looking into creating a 32bit version of the stitching for FFTW and CUDA to increase performance and lower memory requirements, but that is still in development.

**Java Version**

If the Java version continues to have out of memory problems the next thing to try is increasing the amount of memory Java is allowed to use. MIST is written in Java and as such runs in the Java Virtual Machine (JVM). When the JVM is started it is allocated a maximum amount of memory that it is allowed to use. If MIST is being run through ImageJ/Fiji there is a menu option controlling how much memory the JVM gets when ImageJ/Fiji is started. This option can be accessed within Fiji by selecting the menu option "Edit" >> "Options" >> "Memory & Threads ..." which will open a dialog box containing an option "Maximum memory:" in MB. Try increasing this value and selecting "Ok". A reasonable value for this about 75% of the available system memory. Re-launch MIST and see if the memory problem persists when stitching using the Java version. The Fiji FAQ has a [question](http://fiji.sc/Frequently_Asked_Questions#How_do_I_avoid_running_out_of_memory_.28OutOfMemoryError.29.3F) related to managing memory in Fiji. For more advanced Fiji memory management see the [Java Options](http://fiji.sc/Java_Options) page maintained by the Fiji developers.


**FFTW and CUDA versions**

The FFTW and CUDA versions of MIST trade execution speed for higher memory requirements. Therefore if memory requirements are causing the stitching to fail the easiest solution is to fall back and use the Java version. However, if you want to use the FFTW or CUDA versions we will now explore the memory requirements of each.

The FFTW version has a memory pool that holds two types of image data, the 16bit image pixel data, and the double complex FFT data. The size of the memory pool is determined by the image grid being stitched. Memory pool size = min(gridHeight, gridWidth) + 2 + numWorkThreads. MIST iterates over the image grid in a pattern that allows the reuse of the FFT data to prevent requiring the re-computation of any FFT. There is a potential additional numWorkThreads copies of the image pixel data if the input images are not 16bit and a conversion is required from the original format to 16bit.

The CUDA version has a memory pool to manage the image data on the CPU side. The memory pool on the CPU side is the same size as the FFTW version, with the exception that it does not hold any FFT data, it just contains the image pixel data. The FFTs in the CUDA version are computed on the GPU. The GPU needs enough memory to hold the same number of tiles as the memory pool, which is dependent on the size of the image grid. In addition to holding the a copy of the image on the GPU the FFT data must be computed and then stored on the GPU until it is no longer needed (used by every process that needed it to prevent recomputing it). The GPU needs enough memory to hold min(gridHeight, gridWidth) + 2 image tiles pixel and FFT data. In comparison to the FFTW version the CUDA version uses less CPU side memory by shifting the computation and storage of the FFT data to the GPU.

TODO: Have Tim add more details about the memory management in FFTW and CUDA versions


***
###What image types can MIST handle
MIST reads images with the ImageJ image reader packaged with Fiji/ImageJ. Therefore any format that the ImageJ image reader can handle, MIST can handle. The relevant ImageJ image types and formats documentation can be found online in the ImageJ documentation. [ImageJ Documentation on Image Types](http://imagej.nih.gov/ij/docs/guide/146-7.html).


***
###My stitching results look incorrect
In diagnosing any incorrect looking stitching experiment the first step is to ensure that the input parameters are correct. This is easiest to do by going to the MIST GUI Output tab and selecting "Preview Mosaic With No Overlap" for either the entire output grid or a subgrid. Using a subgrid reduces the time required to assemble the zero percent overlap mosaic. Once the zero percent overlap mosaic has been created, visually ensure that the image grid looks properly organized. Common errors include an incorrect Starting Point or Direction.

Include a discussion of the assumptions of the image grid that need to be true for the MIST translation optimization to operate properly.

This will involve explaining the advanced parameters and discussing how to acquire images, dealing with image noise by running a preprocessing filter

need to have clean images, with enough overlap between image, with some features in the overlap region between tiles


***
###What if the output stitched image is too big to be saved
tell them about the subgrid options and the fact that if the image cannot be saved it is because it has more pixels than Java can handle in a single buffered image. The solution is to stitch a subregion using the subgrid options. Or to look at the global positions file to generate a portion of the iamge youself.


***
####I installed the CUDA toolkit, but I am getting a CUDA Exception
Make sure you have rebooted the machine after installing the CUDa toolkit


***
###If the FFTW library doesn't doesn't
discuss pointing to the correct fftw library
.so linux
.dylib for max
and .dll for Windows

have to use the --enabled-shared when compiling the FFTW source
ensure the user has installed/compiled FFTW and


***
###If my performance is not good
discuss where the images are stored, on usb drive, on local hard disk, on local SSD, on network disk
discuss locality of the data and the fact that if the images are not on a close source the read time will dominate the stitching time.
discuss the number of threads on the machine being used to stitch (whether the CPU is being saturated)
discuss whether they have a GPU and what version of it (needs compute capable 2.0) ensure NVidia GPU, not AMD


***
###I have a GPU in my machine but it is not showing up
need an NVidia gpu with certain compute capability


***
###How can stitch from metadata


***
### stithcing of multiple channels and time slices
discuss the useage of the metadata file to perform registration in one channel and assembly in the other channels
discuss the useage of the timeslices
the metadata directoy needs to have the global positions file in it


***
### How do I run MIST without the GUI/Headless
discuss headless on a cluster
launch imageJ in headless mode and specify a macro script .ijm macro script
use the ImagerJ to record a macro
  launch MIST, setup params, hit begin
  copy the resulting recorded macro into an .ijm Fiji macro script and that can be run headless


***
###How do I run the plugin without ImageJ/Fiji
there is currently no way to do this, but you can use our source code available from Github
We do have plans to release a standalone version down the road


***
###If I have an issue, how do I report it. How do I submit a bug report
how to create an issue on github, how to send us the statistics file, what email to post questions concerns
send statistics, all generated metadata text files, screenshot of the resulting image
copy a dump of the log file Fiji produces (the log window) copy the contents and include that in the bug report
