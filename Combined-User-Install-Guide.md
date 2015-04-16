# MIST User Guide

## Contents
* **[MIST User Guide](#mist-user-guide)**
  1. [Launching MIST](#launching-mist)
  2. [Installation Validation Test](#installation-validation-test)
  2. [MIST Graphical User Interface](#mist-graphical-user-interface)
    1. [Input Parameters](#input-parameters)
    2. [Output Parameters](#output-parameters)
    3. [Subgrid Parameters](#subgrid-parameters)
    4. [Advanced Parameters (optional)](#advanced-parameters-optional)
      1. [Java Execution](#java-execution)
      2. [FFTW Execution](#fftw-execution)
      3. [CUDA Execution](#cuda-execution)
    5. [Help](#help)
  3. [MIST Status Frame](#mist-status-frame)
* **[MIST Plugin Installation](#mist-plugin-installation)**
* **[MIST FAQ](#mist-faq)**
  1. [My image filename pattern does not work](#my-image-filename-pattern-does-not-work)
  2. [MIST encountered an Out of Memory problem](#mist-encountered-an-out-of-memory-problem)
  3. [What image types can MIST handle](#what-image-types-can-mist-handle)
  4. [My stitching results look incorrect](#my-stitching-results-look-incorrect)
  5. [What if the output stitched image is too big to be saved](#what-if-the-output-stitched-image-is-too-big-to-be-saved)
  6. [The FFTW version does not work](#the-fftw-version-does-not-work)
  7. [My stitching performance is not good](#my-stitching-performance-is-not-good)
  8. [I have a GPU in my machine but it is not showing up](#i-have-a-gpu-in-my-machine-but-it-is-not-showing-up)
  9. [How to stitch from metadata](#how-to-stitch-from-metadata)
  10. [Stitching time-slices or multiple channels](#stitching-time-slices-or-multiple-channels)
  11. [Submitting issue or bug report](#submitting-issue-or-bug-report)


***

### Launching MIST

1. Start Fiji.
2. Click through the menus: _Plugins >> Stitching >> MIST_
3. Click: _MIST_

***
### Installation Validation Test

In this section, we will walk through setting up running MIST on one of the 5x5 image tile datasets in order to validate that the plugin is installed correctly.

1. Download test images: [Cy5_ImageTiles.zip ~ 54 MB](testdata/Small_Fluorescent_Test_Dataset.zip)
2. Extract Cy5_ImageTiles.zip into a directory
3. [Launch MIST plugin from Fiji](#launching-mist)
4. Select **Load Params** and open '\[extractionPath\]/Small_Fluorescent_Test_Dataset/stitching-params.txt'
5. To manually enter parameters (avoiding **Load Params**) enter the following values into the Input Tab
  1. **Filename Pattern Type**: 'Row-Column'
  2. **Filename Pattern**: 'img_r{rrr}_c{ccc}.tif'
  3. **Starting Point**: 'Upper Left'
  4. **Grid Width**: '5'
  5. **Grid Height**: '5'
6. Modify **Image Directory** to '\[extractionPath\]/Small_Fluorescent_Test_Dataset/image-tiles'
7. Select the Output tab and update **Output Directory** and **Metadata Directory** to define where the output files are to be saved
8. Set **Blending Mode**: to 'Overlay'
8. Update **Display Stitched Image** and **Save Full Stitched Image** to selected/enabled
9. To check the parameters defining the image grid, select **Preview Mosaic With No Overlap** which should generate and display a zero percent overlap tiling of the input images
10. Click **Begin Stitching** to launch
11. Compare the newly generated stitched image to the reference stitched image shipped with the test dataset
  1. Open '\[extractionPath\]/Small_Fluorescent_Test_Dataset/stitched-image/img-stitched-0.tif' in Fiji.
  2. Check that the new stitched image has the same dimensions as the reference
  3. Perform a pixel-wise comparison between the stitched images
    1. Fiji>>Process>>Image Calculator
    2. The operation new stitched image "Difference" reference stitched image should produce an image containing all zeros when using the correct parameters


***

### MIST Graphical User Interface

The MIST plugin consists of five tabs. Below, we outline each tab and discuss all of the parameters. All options labeled with an \* are required in order to start stitching. Each tab contains a **?** button that, when clicked, generates a local copy of this documentation.

***

#### Input Parameters
![](images/InputWindow.png)

> **Save Params** Button - Saves all parameters in MIST to a file.

> **Begin Stitching** Button - Launches the stitching experiment.

> **Load Params** Button - Loads parameters from a file. Note: _Supports loading the statistics file that is generated after each experiment._

> \* **Filename Pattern Type** - Used to specify the type of filename pattern. Possible options: **Sequential** and **Row-Column**. We support all filename types that ImageJ supports. For a list of supported types, please refer to [ImageJ User Guide](http://rsb.info.nih.gov/ij/docs/guide/146-7.html).

> \* **Filename Pattern** - Used to load images from a directory. Changes based on the **Filename Pattern Type**
> * If the **Filename Pattern Type** = **Sequential**, then the **Filename Pattern** expects sequential style numbering.

>         Example 1: Img_pos0001_c01.tif = Img_pos{pppp}_c01.tif
>         Examples 2: Img_pos001_time001.tif = Img_pos{ppp}_time{ttt}.tif
>         {ppp} - Special text that represents position numbering between 0 and 999. Increase the number of p's to represent larger numbers.
>         {ttt} - Special text that represents timeslice number between 0 and 999. Each value of {ttt} will be stitched independently. Increase the number of t's to represent larger numbers. Specifying time slices is optional.

> * If the **Filename Pattern Type** = **Row-Column**, then the **Filename Pattern** expects row-column style numbering.

>         Example 1: Img_r1_c1.tif = Img_r{r}_c{c}.tif
>         Example 2: Img_row01_col01_time01.tif = Img_row{rr}_col{cc}_time{tt}.tif
>         {rr} - Special text for row numbering between 0 and 99. Increase the number of r's to represent larger numbers.
>         {cc} - Special text for column numbering between 0 and 99. Increase the number of c's to represent larger numbers.
>         {ttt} - Special text that represents timeslice number between 0 and 999. Each value of {ttt} will be stitched independently. Increase the number of t's to represent larger numbers. Specifying time slices is optional.

> \* **Image Directory** - The directory where the source images are located. Select browse to open a directory browser.

> \* **Starting Point** - The starting point of the microscope scan. Possible options: **Upper Left**, **Upper Right**, **Lower Left**, and **Lower Right**.

> \* **Direction** - The direction the microscope moves. Possible options: **Vertical Combing**, **Vertical Continuous**, **Horizontal Combing**, and **Horizontal Continuous**.

> **Assemble from metadata** - Generates the image mosaic using metadata from a previous run. **Important**:_You must specify the metadata directory in the [output tab](#output-parameters) to refer to the metadata directory of your previous run._

> \* **Grid Width** - The number of images in a row (The number of columns, the width of the image grid)

> \* **Grid Height** - The number of images in a column. (The number of rows, the height of the image grid)

> **Timeslices** - The number of timeslices to stitch. Leave this field blank to stitch all timeslices. To stitch timeslices you must add the spcial format text **{ttt}** to the **File Pattern**. This input supports a comma separated list and/or a range using a '-'.
>          Example: "1-25,35,45" stitches timeslices 1 through 25, 35, and 45.
***

#### Output Parameters
![](images/OutputWindow.png)

> **Use Image Directory as Output Directory** - Sets the output directory to be the same as the input directory.

> **Output Directory** - Specifies the location to save images and run statistics.

> Files that are saved:
> * **{namePrefix}**stitched-**{#}**.tiff
> * **{namePrefix}**statistics.txt

>         {namePrefix} - the prefix used in "Filename Prefix"
>         {#} - The timeslice number (0 if no timeslices are used)

> **Filename Prefix** - The prefix given to output files.

> **Metadata Directory** - The directory where metadata is written.

> Files that are saved:
> * global-positions-{#}.txt
> * relative-positions-{#}.txt
> * relative-positions-no-optimization-{#}.txt
> * hillclimb-startings-positions-{#}.txt

>         {#} - The timeslice number (0 if no timeslices are used)

> **Blending mode** - Selects the blending mode to be used for computing the mosaic image.
> Blending Types:
> * Overlay - Choose only one pixel from overlapping pixels based on highest accuracy
> * Linear - Smoothly alters the intensity of the overlapping area between images. Smoothness is determined by alpha. Value should be between (0, 5]
> * Average - Computes the average intensity

> **Warning:**: _RGB images may cause out of memory issues for linear and average blending. When generating the mosaic of RBG images it is recommended to use overlay images._

> **Display Stitched Image** - Opens the blended image mosaic into Fiji.

> **Save Full Stitched Image** - Writes the blended image mosaic to the **Output Directory**.

> **Update** Button - Updates the estimated stitched image file size.

> **Preview Mosaic With No Overlap** - Opens the image mosaic into Fiji assuming 0% overlap.

> **Warning**: _Large image grids can cause out of memory errors. If the number of pixels in the output stitched image exceeds 2147483647 (2<sup>31</sup>-1), then the stitched image must be exported using an alternative method. (imagePixelWidth*imagePixelHeight < 2147483647)_

***

#### Subgrid Parameters
![](images/SubgridWindow.png)

> **Use full grid** - Updates the subgrid to use the full grid of images.

> **Start Col** - The start column for the subgrid.

> **Start Row** - The start row for the subgrid.

> **Extent Width**- The width for the subgrid.

> **Extent Height** - The height for the subgrid.

***

#### Advanced Parameters (optional)
![](images/AdvancedWindow.png)

> **Number of FFT Peaks** - Specifies the number of peaks to check when computing the phase correlation image alignment method. We have determined that modifying this value can yield more accurate pre-optimization displacements. This value should not exceed 10. (Default: 2)

> **Stage Repeatability** - Sets the stage repeatability variable when computing the global optimization. This value is used to represent the repeatability of the microscope stage movement. It is used for determining the search space of the hill climbing algorithm.

> **Horizontal overlap** - Sets the horizontal overlap variable when computing the global optimization. This value is used to filter translations as good or bad. Good translations are used to identify the optimal starting position for the hill climbing algorithm. Setting this value can improve the accuracy of the image mosaic.

> **Vertical overlap** - Sets the vertical overlap variable when computing the global optimization. This value is used to filter translations as good or bad. Good translations are used to identify the optimal starting position for the hill climbing algorithm. Setting this value can improve the accuracy of the image mosaic.

> **Overlap uncertainty** - Sets the overlap uncertainty variable when computing the global optimization. This value is used to specify the range when filtering translations as good or bad. It is used in conjunction with the horizontal and vertical overlap variables.

> **Stitching Program** - Selects which type of program to execute.
> * Auto - Determine which program to use. First checks if FFTW is available, if it is not then it falls back to Java.
> * Java - Uses the pure java implementation. This version uses single precision values, but is not as accurate as FFTW and CUDA.
> * FFTW - Uses FFTW libraries.
> * CUDA - Uses NVIDIA CUDA GPUs.

***

##### Java Execution
![](images/JavaWindow.png)

> **CPU worker threads** - Number of parallel workers to spawn (should not exceed number of CPU cores)

***
##### FFTW Execution
![](images/FftwWindow.png)

> **CPU worker threads** - Number of parallel workers to spawn (should not exceed number of CPU cores)

> **FFTW Plan Type** - The type of FFTW plan to generate
> * Measure - Default, short creation time, usually ideal runtimes
> * Patient - Long planning time, more robust runtimes
> * Exhaustive - Very long planning time, most robust runtimes

> _Note: FFTW plans can be saved and reused to eliminate planning time._

> **Save Plan?** - Saves the FFTW plan that is generated to file.

> **Load Plan?** - Loads the FFTW plan from file.

> **FFTW Library File** - Specifies the FFTW library file to load.
> Example Files:
> * Windows: libfftw3.dll (this library is packaged with MIST in the "Fiji.app/lib/fftw" directory)
> * Linux: libfftw3.so (default installation location "/usr/local/lib")
> * Mac OSX: libfftw3.dylib (default installation location "/usr/local/lib")

> **Plan Location (or file)** - The location to load FFTW plans. If a file is specified, the file will be used when loading the plan. This path is also used for saving plans.

> _Note: [FFTW installation instructions](https://github.com/NIST-ISG/MIST/wiki/Install-Guide#fftw-installation)_

***
##### CUDA Execution
![](images/CudaWindow.png)

> **CPU worker threads** - Number of parallel workers to spawn (should not exceed number of CPU cores)

> **Execute Device Query** - Queries for all GPUs installed on the system and prints the information to the log.

> **Refresh Device Table** - Forces the table to re-query all GPUs and repopulate the table.

> **GPU Table** - Displays all available GPUs found on the machine. To use one (or more) GPUs, click the check box in the **Selected?** column.
> _Note: GPUs have limited memories, it is recommended to use GPUs with at least 1 GB of graphics memory depending on the size of the image grid._

> _Note: [CUDA Installation instructions](https://github.com/NIST-ISG/MIST/wiki/Install-Guide#cuda-installation)_

***

#### Help
![](images/HelpWindow.png)

> **Log Level** - Sets the log level for the user interface and the stitching execution.
> Possible Options:
> * None - No logging
> * Mandatory - Logs important information
> * Helpful - Logs helpful information
> * Info - Logs informative information
> * Verbose - Logs all information

> _Note: The lower logging stack includes the logging levels above. Example: Helpful, includes Mandatory._

> **Debug Level** - Sets the debug level for the user interface and the stitching execution.
> Possible Options:
> * None - No debug logging
> * Mandatory - Logs important debug information
> * Helpful - Logs helpful debug information
> * Info - Logs informative debug information
> * Verbose - Logs all debug information

> _Note: The lower logging stack includes the logging levels above. Example: Helpful, includes Mandatory._

> **Open Help (PDF)** - Opens this document in PDF format.

***
### MIST Status Frame
![](images/MISTStatus.png)

> **Progress** - If timeslices are used, shows the current timeslice, total timeslices, and number of groups (if entered as a comma separated list in the input parameters).

> **Progress bar** - Shows the % progress made for the current experiment.

> **Log Level** - Sets the log level for the user interface and the stitching execution.
> Possible Options:
> * None - No logging
> * Mandatory - Logs important information
> * Helpful - Logs helpful information
> * Info - Logs informative information
> * Verbose - Logs all information

> _Note: The lower logging stack includes the logging levels above. Example: Helpful, includes Mandatory._

> **Debug Level** - Sets the debug level for the user interface and the stitching execution.
> Possible Options:
> * None - No debug logging
> * Mandatory - Logs important debug information
> * Helpful - Logs helpful debug information
> * Info - Logs informative debug information
> * Verbose - Logs all debug information

> _Note: The lower logging stack includes the logging levels above. Example: Helpful, includes Mandatory._

> **Cancel Execution** - Safely stops execution and releases used resources.

***
\* - required in order to start stitching



***
***
# MIST Plugin Installation

Installing the plugin into [Fiji](http://fiji.sc/Fiji) is simplified using Fiji's update site manager. If the machine is not configured for the network then please refer to the [manual installation](https://github.com/NIST-ISG/MIST/wiki/Install-Guide#manual-installation).


### Update Site Installation

1. Open Fiji
2. Help >> Update Fiji
3. Manage update sites
4. Activate **MIST** by selecting check box
5. Close and Apply Changes
6. Plugin is installed in Plugin >> Stitching >> MIST

Or

1. Open Fiji
2. Help >> Update Fiji
3. Manage update sites
4. Click "Add"
5. Enter Name: "MIST" and URL: http://sites.imagej.net/NIST-ISG-MIST/
6. Close and Apply Changes
7. Plugin is installed in Plugin >> Stitching >> MIST

### Manual Installation

1. Download the latest version of the MIST plugin from [MIST Plugin Download](https://isg.nist.gov/deepzoomweb/resources/csmet/pages/image_stitching/downloads/MIST-plugin.zip)
2. Extract the contents of the zip file into your Fiji.app folder
3. Restart Fiji
4. Plugin is installed in Plugins >> Stitching >> MIST


# FFTW Installation
FFTW (Fastest Fourer Transform in the West, http://fftw.org ) is a C implementation out of MIT that computes the discrete Fourier transform. The plugin loads the library at run-time and uses the high performance FFTW functions in Java.

**Requirements:**

1. Fiji (64-bit version)


Note: _64-bit Windows systems should be able to run the FFTW version without additional setup._

## FFTW Installation on Unix (64-bit Mac OSX/Linux)

1. Download fftw-3.3.4.tar.gz from http://www.fftw.org/download.html
2. Extract source code to directory (tar xzvf fftw-3.3.4.tar.gz)
3. From a terminal locate source code and run the following commands:

>         ./configure --enable-shared
>         make
>         sudo make install

 (If configure fails, additional compilers and/or libraries may be needed)

4. Launch the Fiji MIST plugin
5. Specify the FFTW library file in the _Advanced FFTW Options_ [FFTW options user guide](https://github.com/NIST-ISG/MIST/wiki/User-Guide#fftw-execution)  (default FFTW installation location is in /usr/local/lib)
  1. Linux library name example: _libfftw3.so_ (or similar)
  2. MacOSX library name example: _libfftw3.dylib_ (or similar)
6. You should now be able to launch MIST using FFTW

## FFTW Installation using MacPorts

1. From the command-line: `sudo port install fftw-3`
2. Launch the Fiji MIST plugin
3. Specify the FFTW library file in the _Advanced FFTW Options_ [FFTW options user guide](https://github.com/NIST-ISG/MIST/wiki/User-Guide#fftw-execution)  (default FFTW installation location is in /usr/local/lib)
  1. Linux library name example: _libfftw3.so_ (or similar)
  2. MacOSX library name example: _libfftw3.dylib_ (or similar)
4. You should now be able to launch MIST using FFTW

# CUDA Installation

CUDA is the Compute Unified Device Architecture and is a language developed by NVIDIA. It is used to execute code on NVIDIA GPUs to obtain high performance.

**Requirements:**

1. NVIDIA GPU installed on your system
2. CUDA toolkit version 6.5
3. Fiji 64-bit

Once the CUDA toolkit is installed a computer restart might be required before stitching can take advantage of your GPU.

### CUDA Toolkit v6.5 installation on Windows/Linux/MacOSX

1. Download CUDA toolkit v6.5 for the appropriate operating system version [CUDA Toolkit 6.5](https://developer.nvidia.com/cuda-toolkit-65)
2. Install the CUDA Tookit
  1. For Windows: Launch the executable and complete the installation
  2. For MacOSX: [Toolkit MacOSX installation guide](http://docs.nvidia.com/cuda/cuda-getting-started-guide-for-mac-os-x/index.html#axzz34MbYZuma)
  3. For Linux: [Toolkit Linux installation guide](http://docs.nvidia.com/cuda/cuda-getting-started-guide-for-linux/index.html#axzz34MbYZuma)
3. Restart your computer
4. Open Fiji and run MIST plugin
5. CUDA option should be available in the MIST plugin.



***
***
#MIST FAQ

##Contents
1. [My image filename pattern does not work](#my-image-filename-pattern-does-not-work)
2. [MIST encountered an Out of Memory problem](#mist-encountered-an-out-of-memory-problem)
3. [What image types can MIST handle](#what-image-types-can-mist-handle)
4. [My stitching results look incorrect](#my-stitching-results-look-incorrect)
5. [What if the output stitched image is too big to be saved](#what-if-the-output-stitched-image-is-too-big-to-be-saved)
6. [The FFTW version does not work](#the-fftw-version-does-not-work)
7. [My stitching performance is not good](#my-stitching-performance-is-not-good)
8. [I have a GPU in my machine but it is not showing up](#i-have-a-gpu-in-my-machine-but-it-is-not-showing-up)
9. [How to stitch from metadata](#how-to-stitch-from-metadata)
10. [Stitching time-slices or multiple channels](#stitching-time-slices-or-multiple-channels)
11. [Submitting issue or bug report](#submitting-issue-or-bug-report)


***
##My image filename pattern does not work
The **Filename Pattern** is used to match specific image files within the **Image Directory**. 

There are two types of **Filename Pattern**, [Sequential](#sequential) and [Row-Column](#row-column), both of which can handle [Timeslices](#timeslices).

MIST adopts the ImageJ/Fiji notation of using curly brackets "{" and "}" to denote a block of characters that are replaced with numbers. The block "{ppp}", where the character "p" is a placeholder for a number digit, represents numbers from 000 to 999. Each letter between two curly brackets is replaced with a digit between 0 and 9. 

####Sequential
Sequential **Filename Pattern Type**s have only one set of curly brackets "{}" that denotes the image's position in the image grid. The special character "p" must be used between the curly brackets. Therefore, a valid sequential filename pattern must have one set of curly brackets "{p}" with at least one "p" character between the curly brackets. 

Examples:
* Img\_pos001.tif = Img\_pos{ppp}.tif
* Img0001.png = Img{pppp}.png
* ImageName01.tif = ImageName{pp}.tif
* If a dataset has a sequence of 789 files
  * common name "Dataset01\_" 
  * with a 6 digit numbering \(ex. Dataset01_000001.tif\)
  * Then a valid filename pattern is: "Dataset01\_000{ppp}.tif" or "Dataset01_{pppppp}.tif"

####Row Column
Row-column **Filename Pattern Type**s have two sets of curly brackets "{r}" "{c}". One block denotes the image's row index within the image grid and uses the special character "r". The other block denotes the image's column index within the image grid and uses the special character "c". For a valid row-column **Filename Pattern** there must be one "{r}" block with at least one "r" between the curly brackets and one "{c}" block with at least one "c" between the curly brackets. 

Examples:
* Img\_row01\_col01.tif = Img\_row{rr}\_col{cc}.tif
* Img\_r0001\_c0001.png = Img\_r{rrrr}\_c{cccc}.png
* ImageName\_001\_001.tif = ImageName\_{rrr}\_{ccc}.tif

The usage of "{p}" or "{r}" and "{c}" must match the **Filename Pattern Type** selected. If the **Filename Pattern** contains "{p}" the sequential **Filename Pattern Type** must be selected. If the **Filename Pattern** contains "{r}" and "{c}" then row-column **Filename Pattern Type** must be selected. 

####Timeslices
MIST can also handle stitching a series of independent 2D image grids. For example a time-lapse series of image grids. The time-slice stitching is controlled by an additional set of curly brackets in the **Filename Pattern** with the "{ttt}" special text. Setting the **Timeslices** field in the input tab of the MIST GUI controls which of the available time-slices will be stitched. The special text "{ttt}" must be used regardless of whether the independent 2D image grid are time slices of z stack slices.

Examples:
* Img\_pos001\_time01.tif = Img\_pos{ppp}\_time{tt}.tif
* Img\_r0001\_c0001\_t001.png = Img\_r{rrrr}\_c{cccc}\_t{ttt}.png
* ImageName\_001\_001\_01.tif = ImageName\_{rrr}\_{ccc}\_{tt}.tif
* Dataset01_000001.tif = Dataset{tt}\_000{ppp}.tif


***
##MIST encountered an Out of Memory problem
There are four different execution modes MIST can run:
* [Auto](#java-mode)
* [Java](#java-mode)
* [FFTW](#fftw-mode)
* [CUDA](#cuda-mode)

The mode selection exists in the Advance options tab in the GUI. Auto mode uses the FFTW mode if it can find the required native libraries and the Java mode if not. 

The FFTW and CUDA modes are more memory intensive than the Java mode.

**If you are having memory problems first attempt to stitch using the slower, but less memory intensive Java mode.**

####General Memory Management
MIST will attempt to avoid out of memory problems by detecting the available memory and adjusting the execution accordingly. MIST will first attempt to store all the image tiles in the image grid in memory to prevent spending time re-reading. If there is not enough memory to do this, it will enable the releasing of image tiles which will result in holding just the memory pool size images in memory and re-reading image tiles as required. If there is still not enough memory, MIST will lower the number of compute threads being used to reduce the size of the required memory pool. If all these strategies fail, MIST will run the stitching using a sequential Java version which requires a two images and two FFT data arrays in memory. With the sequential Java version the developers were able to stitch a 20x30 image tile gird consisting of 12MB image tiles using just 200MB of JVM memory. 

####Java Mode
If the Java mode does not have enough memory the first try increasing the amount of memory Java is allowed to use. 

If MIST is being run through ImageJ/Fiji there is a menu option controlling the amount memory it is allowed to use. Select the menu option "Edit" >> "Options" >> "Memory & Threads ..." which opens a dialog box containing an option "Maximum memory:" in MB. Increase this value and select "Ok". A reasonable value is about 75% of the available system memory. Restart Fiji to apply the new memory limit and re-launch MIST to see if the memory problem persists. 

The Fiji FAQ has a [question](http://fiji.sc/Frequently_Asked_Questions#How_do_I_avoid_running_out_of_memory_.28OutOfMemoryError.29.3F) related to managing memory in Fiji. 

For more advanced Fiji memory management information see the [Java Options](http://fiji.sc/Java_Options) page maintained by the Fiji developers.

####FFTW Mode
The FFTW mode has a memory pool that holds two types of image data, the 16bit image pixel data, and the double complex FFT data. The size of the memory pool is determined by the size of the image grid being stitched. Memory pool size = min(gridHeight, gridWidth) + 2 + numWorkThreads. MIST iterates over the image grid in a pattern that allows the reuse of the FFT data to prevent requiring the re-computation of any FFT. There is a potential additional numWorkThreads copies of the image pixel data if the input images are not 16bit and a conversion is required from the original format to 16bit.

Unlike the Java mode, FFTW allocates native system memory in addition to memory within the JVM. When determining the available memory, MIST relies on the available JVM memory as an estimation of the available system memory.

####CUDA Mode
The CUDA mode has two types of memory, pinned memory that exists on both the GPU and the CPU, and GPU resident memory. In addition to the pinned memory, the CUDA version needs enough CPU side memory to hold the pixel data for each image tile in the memory pool. For pinned memory, there are two double precision arrays the size of the images, and two integer arrays the size of the images. This memory is per GPU, not per memory pool element. The GPU resident memory required consists of four double precision arrays the same size of the images and one double complex array the size of the image per memory pool element. The size of the memory pool is defined by the size of the image grid, min(gridHeight, gridWidth) + 2. On the CPU side, one image tile (at 16bit precision) needs to be stored per memory pool element.

Unlike the Java mode, CUDA allocates native memory on the GPU in addition to memory within the JVM. 


***
##What image types can MIST handle
Any image type that Fiji/ImageJ can read. MIST uses the ImageJ image reader contained within Fiji/ImageJ. The relevant ImageJ image types and formats documentation can be found online in the ImageJ documentation. [ImageJ Documentation on Image Types](http://imagej.nih.gov/ij/docs/guide/146-7.html).


***
##My stitching results look incorrect
The following are possible reasons for incorrect looking stitching:
* [Incorrect Input Parameters](#incorrect-input-parameters)
* [Image Overlap Assumptions](#image-overlap-assumptions)
* [Stage Actuator Movement Model](#stage-actuator-movement-model)
* [Advanced Parameters Required](#advanced-parameters-required)
* [Input Image Issues](#input-image-issues)

An explanation of the Advanced parameters is included for more detailed control



####Incorrect Input Parameters
The best way to verify the input parameters is by previewing the image grid using zero percent overlap between images. This allows you to visually check that neighboring regions look like they should overlap, and that the arrangement of images is reasonable. 

To generate a zero percent overlap mosaic go to the Output tab in the GUI and select **Preview Mosaic With No Overlap**. This will construct a no overlap mosaic. Visually ensure that the image grid look properly organized. Check for corresponding image features between regions that should overlap. Common errors include an incorrect **Starting Point**, **Direction**, **Grid Width**, or **Grid Height**.

If the zero percent overlap is taking too long to generate you can define a sub-grid using the Subgrid tab and the preview will only be generated for the subgrid.

####Image Overlap Assumptions
There are several assumptions that must hold for MIST to be able to stitch a dataset. 

The image tiles must be arranged in a rectangular grid and overlap with each other. The overlaps between images must be approximately constant in the horizontal direction and approximately constant in the vertical direction. For example, the overlap between each image tile and its northern neighbor should be 10% &plusmn; 5%. The percent **Overlap Uncertainty** \(5% in this example\) is an advanced parameter with a default value of 5%. The uncertainty allows for errors in the stage movement.

####Stage Actuator Movement Model
A motorized mechanical XY-Stage is used to move a sample with respect to the microscope's optical imaging system. This movement is done by two independent stepper motor linear actuators, one for each direction.

It is important to understand the mechanical limitations of a stepper motor linear actuator with regards to its repeatability.

_Repeatability_: Repeatability is the ability of a device to reach a specific location multiple times. It does not take into account the trueness of the position but rather the ability to go back to that position. Many times the actuator will follow a slightly bowed or twisted path due to imperfect construction. The repeatability is the measure of uncertainty relative to a given actuator movement. The repeatability cannot be calibrated, but it can be measured for any microscope stage. Each time the stage controller requests a position value, the actual resulting position is within repeatability of the requested value.

In a grid tiling, the positions \(x,y\), that the stage will go to, have an uncertainty equal to the stage repeatability \(x &plusmn; r,y &plusmn; r\). However, translations \(dx,dy\) computed in the vertical or horizontal directions between consecutive tiles are differences between respective positions. Thus, the uncertainty on the computed translation values is 2*repeatability \(dx &plusmn; 2r,dy &plusmn; 2r\).

When computing vertical translations between two consecutive tiles, the dx and dy components will correspond to the projection of the stage displacement on the camera coordinate systems \(which might have a fixed rotational angle\) with an uncertainty equal to 2*repeatability. 

We use this information to estimate the stage repeatability from the computed translations.

####Advanced Parameters Required
If the input parameters are correct and the image grid conforms to the expectations, then there are several advanced parameters that can be adjusted.

Under the Advanced tab of the MIST GUI there are two types of parameters, those tied to **Stitching Program** type \(Auto, Java, FFTW, CUDA\), and those that are not. The parameters tied to the **Stitching Program** type change based on which program type is selected and are used exclusively to control runtime details of how those techniques execute; no algorithm controls are found under the **Stitching Program** type options.

The advanced parameters that control how the MIST algorithm operates are: \(**Number of FFT Peaks**, **Stage Repeatability**, **Horizontal Overlap**, **Vertical Overlap**, **Overlap Uncertainty**\). 

Of these three **Horizontal Overlap** and **Vertical Overlap** are concerned with the organization of the image grid. **Overlap Uncertainty** is concerned with how constant the overlaps between images are. 

To attempt to correct a stitching results, first ensure that the computed values \(generated by MIST\) for the vertical and horizontal overlap are correct. These values are output to both the Log and the statistics text file \(in the specified **Metadata Directory**\). If either value does not match expectations you can override the computed values by specifying the correct one using the **Horizontal Overlap** and **Vertical Overlap** advanced parameters.

**Overlap Uncertainty** defines the amount of error allowed in the overlap between image tiles. This value is set to 5% by default. Generally this value should be altered last of any of the advanced parameters as it can only improve the stitching results when the overlaps between image tiles vary greatly. As you increase the **Overlap Uncertainty** the translation range filtering considers more translations valid, which improves the results if the image overlaps are variable, but will harm the results otherwise.

**Number of FFT Peaks** determines how many potential translations are tested looking for an optimal one. Increasing this value can improve the stitching at the cost of compute time.

**Stage Repeatability** allows you to override the computed repeatability. See the section on the [Stage Actuator Movement Model](#stage-actuator-movement-model) for an explanation of the repeatability. **Stage Repeatability** is measured in pixels. This value should be tied to the mechanical repeatability of the XY-stage used to acquire the image grid. MIST will compute a repeatability estimate from the translations as part of stitching. If MIST estimates an unreasonably large repeatability it is advisable to limit it. Conversely, if MIST estimates an unreasonably small stage repeatability it is advisable to increase it, allowing MIST to search a slightly larger space trying to find the optimal translations. The mechanical stages the developers tested with have repeatability values of 1-5 pixels. 

####Input Image Issues
If trying several different combinations of advanced parameters has not been able to fix the stitching there might be something about the input images themselves that MIST struggles with.

The error metric used to compare images is not robust against noise, so noisy image can cause stitching problems. 

When testing the algorithm the developers encountered a test case where the image background was just Gaussian noise. To stitch this example the developers had to run the images through a preprocessing median filter, stitch the filtered images to generate the global positions file, and then use MIST's **Assemble From Metadata** option to use the global positions computed on the filtered images to assemble the original unfiltered images into a stitched image.

See the section on [how to stitch from metadata](#how-to-stitch-from-metadata) for details on how to stitch from metadata.

The other major input image issue encountered during testing was a lack of features in the overlap region. For example, if there is nothing but smooth background in the overlap region MIST is going to have trouble aligning those images. 

The developers are interested in problematic data sets. Issues with stitching can be submitted to nist-mist@nist.gov or [MIST Github Issues Page](https://github.com/NIST-ISG/MIST/issues).


***
##What if the output stitched image is too big to be saved
MIST is written in Java which has a maximum size for any array. The ImageJ image writer that MIST relies on uses a Java array to store the pixel data imposing a limit on the size of images that can be saved. 

**If the number of pixels in the output stitched image exceeds 2147483647 (2<sup>31</sup>-1) then the stitched image cannot be saved.**

In other words, the image height in pixels multiplied by the image width in pixels must be less than 2147483647.

If the resulting stitched image cannot be saved using MIST there are two ways to get around this. The first is to stitch a sub-gid using the sub-grid options tab. This will stitch a smaller region and if that region is smaller than the maximum size the iamge can be saved. The other option is to stitch the full grid without saving or displaying the resulting stitched image. This will allow MIST to stitch the images and generate the global positions metadata file. This file contains the global positions of every image in the grid. It can then be parsed and assembled using another software package.


***
##I installed the CUDA toolkit, but I am getting a CUDA Exception
Installing the CUDA toolkit might require a restart after the installation completes. If you attempt to run the MIST CUDA stitching before performing the restart you might get a CUDA Initialization error. If this happens restart your machine to allow the CUDA device to be initialized when MIST starts.

Alternatively, ensure that you have the correct version of the CUDA toolkit installed. See the [Install Guide](https://github.com/NIST-ISG/MIST/wiki/Install-Guide) for details.


***
##The FFTW version does not work
If the FFTW **Stitching Program** type does not work the most likely reason is MIST cannot find the required library file. 

FFTW uses compiled native libraries to perform fast Fourier Transforms. Without these native libraries the FFTW version cannot run. 

Details are available by operating system:
* [Windows](#windows)
* [OSX](#osx)
* [Linux](#linux)

####Windows
For Windows the correct FFTW library file should have been included with the plugin installation. To confirm this navigate to the folder where Fiji is installed. Then confirm the file "libfftw3.dll" exists in the path "lib" >> "fftw" in the directory Fiji is installed. The file might not be named exactly "libfftw3.dll", however it will always end in ".dll". If that file exists then confirm that MIST is pointing at that location in the advanced parameters tab. Open MIST, select the Advanced tab, select the FFTW **Stitching Program** type. Verify that **FFTW Library File** contains the path to the "libfftw3.dll" file you confirmed exists. Ensure the path does not just point to the correct folder, make sure that it points right at the library file. For example, "C:\\Fiji.app\\lib\\fftw\\libfftw3.dll".

####OSX
For OSX (Mac) you must install FFTW before you are able to use the FFTW **Stitching Program** type. See the FFTW [installation guide](https://github.com/NIST-ISG/MIST/wiki/Install-Guide) for instructions on how to install FFTW.

Once FFTW in installed ensure that the **FFTW Library File** parameter under the MIST Advanced parameters tab points to the location where FFTW was installed. The library file should end with ".dylib". The default location for the FFTW library is in "/usr/local/lib". 

#### Linux
For Linux you must install FFTW before you are able to use the FFTW Stitching Program type. See the FFTW [installation guide](https://github.com/NIST-ISG/MIST/wiki/Install-Guide) for instructions on how to install FFTW.

Once FFTW in installed ensure that the "FFTW Library File" parameter under the MIST advanced parameters tab points to the location where FFTW was installed. The library file should end with ".so". The default location for the FFTW library is in "/usr/local/lib". 


***
##My stitching performance is not good
There are many factors that can impact the performance of the MIST stitching. 
* [Image Locality](#image-locality)
* [Memory Capacity](#memory-capacity)
* [CPU Saturation](#cpu-saturation)


####Image Locality
The largest factor in the stitching performance is where the images are located. 

MIST is designed with the expectation that the image to be stitched are stored on a local internal hard drive on the computer performing the stitching.

Other image source options are included here ranked from slowest to fastest.
* Network hard drive connected using LAN (Ethernet)
* Any external drive connected using USB
  * USB 3.0 (the blue connector) is faster than USB 2.0
* Local hard drive
* Local SSD

If the images are not local, read time will dominate the stitching time.

####Memory Capacity
If the images are stored on a local disk, the next performance bottleneck is a lack of system memory. 

If the computer performing the stitching does not have enough memory to hold all image tiles in memory, tiles will be release and re-read as required slowing down the computation. 

When possible MIST will trade memory usage for compute time, increasing the required memory to lower the compute time. MIST is able to stitch your data even with low memory, but it will just be slow. The ideal case is when the computer has enough memory to store all image tiles in memory to allow MIST to read each image tile once and only once.

####CPU Saturation
If memory is not an issue then the next bottleneck is the CPU. 

Modern CPUs often have many cores and it might take several threads of compute work to saturate the CPU. MIST has an advanced parameter that controls how many **CPU Worker Threads** are used. By default this value is set to the number of cores available on the computer in an attempt to saturate the CPU by providing it enough work. Increasing the number of **CPU Worker Threads** beyond the default is strongly discouraged. The number of **CPU Worker Threads** should only be used to artificially throttle the CPU.

If the fully saturated CPU is not providing the performance you require a GPU can be added to accelerate the MIST stitching computation. 

One of the MIST **Stitching Program** types is CUDA, which utilizes an NVidia GPU to accelerate the computation. The GPU needs to be CUDA compute capable 2.0 or greater. Also only NVidia GPUs will work as MIST relies on the CUDA toolkit which only works with NVidia GPUs. It is recommended that any GPUs have at least 1GB of graphics memory, but the actual required memory depends on the size of the image grid. For larger grids, 2GB or 4GB of graphics memory might be required. See the question [MIST encountered an Out of Memory problem](#mist-encountered-an-out-of-memory-problem), specifically the [CUDA Mode](#cuda-mode) subsection for details on the GPU memory required.


***
##I have a GPU in my machine but it is not showing up
Under the MIST Advanced parameters tab select the CUDA **Stitching Program** type. Press the button labeled **Execute Device Query** to call the CUDA device query and find which GPUs the CUDA system can find connected. If you expect to see a GPU which does not show up, check that you have the proper version of the CUDA toolkit is installed. See [CUDA Install Guide](https://github.com/NIST-ISG/MIST/wiki/Install-Guide) for directions on how to install the CUDA toolkit version that is required. If the proper toolkit is installed and the GPU does not show up, the GPU might not have the required compute capability, or it might not operate with CUDA in the manner MIST is expecting. Debugging GPU compatibility is beyond the scope of this FAQ.


***
##How to stitch from metadata
To stitch from metadata there must be a previous execution of MIST that generated the metadata the current stitching will use. In the previous run, MIST output several metadata files into the directory indicated by the **Metadata Directory** specified in the Output tab. To setup the new stitching from metadata, enter the new image grid information into the Input tab. Turn the **Assemble From Metadata** checkbox on. In the Output tab enter into **Metadata Directory** the filepath to the directory holding the metadata files from which to stitch. If you don't want to overwrite the previous run, change the output **Filename Prefix** so that the image about to be created is named differently than the previous one. Alternately, the **Output Directory** and **Metadata Directory** can differ from the previous run of MIST as long as you copy the global positions text file from the previous run **Metadata Directory** into the current run **Metadata Directory**.


***
##Stitching time-slices or multiple channels
MIST is designed to stitch 2D image grid datasets. It does not address volumetric or 3D stitching which requires a system to identify and correlate features across a third dimension. However, MIST has the facility for handling a sequence of independent image grid. This ability to iterate over a series of independent image grids enables both time-lapse stitching, as well as z-stack stitching. Since each stitched image grid is independent, MIST does not care whether it is iterating over time-slices, or z-stacks.

####Time-slices
To control time-lapse \(z-stack\) stitching an new special format character needs to be added to the **Filename Pattern** to tell MIST where in the image filenames the time-slice number is. This new special character follows all of the rules laid out in the question: [My image filename pattern does not work](#my-image-filename-pattern-does-not-work). The special text for the time-slice is "{ttt}". If MIST finds one or more "t" characters between curly braces when parsing the **Filename Pattern** it will know to look for time-slices. 

To control which time-slices are stitched there is a field in the Input tab called **Timeslices** which takes a comma separated list and/or number range to specify the time-slice numbers you want MIST to stitch. For example, the **Timeslices** input could be "1-25,35,45" which would stitch timeslices 1 through 25, 35, and 45. 

See [My image filename pattern does not work](#my-image-filename-pattern-does-not-work) for example **Filename Pattern**s.

Anytime the concept time-slices was used here it can be replaced with z-slices, or any other independent set of image girds.

####Multiple channels
MIST does not currently support the direct stitching of multiple image channels. 

However, by taking advantage of the assemble from metadata functionality one can perform the same task. If you have a dataset with two channels that you want to stitch, first select which channel to use for stitching. Setup and run MIST for this channel. To assemble the second channel using the same translations the first channel generated, re-launch MIST. In the input tab update the **Filename Pattern** to reflect the second channel. Select **Assemble From Metadata**. In the output tab keep the same **Output Directory** and **Metadata Directory**. Change the output filename prefix to something different than what was used for the first channel. Select **Begin Stitching** and MIST will use the global positions file it finds in the **Metadata Directory** to assemble the new channel into a stitched image. So long as the **filename Prefix** is different per channel there should be no name conflicts.

The global positions metadata file is what MIST uses to assemble from metadata. If you want to put each channel into a different **Output Directory** and **Metadata Directory**, simply ensure that you have copied the global positions text file into the **Metadata Directory** of the channel you are trying to assemble from metadata.


***
##Submitting issue or bug report
The code for MIST is being stored and managed on Github which has the functionality to report and track issues. To report a bug go to the [MIST Github page](https://github.com/NIST-ISG/MIST) and select "Issues" on the right hand side of the page. Or go directly to the [Issues page](https://github.com/NIST-ISG/MIST/issues). To create a new issue select the green "New Issue" button on the top right side of the page.

When posting in issue please be as specific as you can and if possible include the following data generated by MIST from the stitching experiment that encountered the error.

1. The contents of the Log window in Fiji.
  * done by clicking the menu option "File" >> "Save As" on the Log window
2. The relevant metadata files
  * statistics file \(important\)
  * global positions file
  * relative positions file
  * relative positions no optimization file


If you have questions or issues regarding MIST feel free to email the developers at:

nist-mist@nist.gov
