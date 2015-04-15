#MIST FAQ

##Contents
1. [My image filename pattern does not work](#my-image-filename-pattern-does-not-work)
2. [MIST encountered an Out of Memory problem](#mist-encountered-an-out-of-memory-problem)
3. [What image types can MIST handle](#what-image-types-can-mist-handle)
4. [My stitching results look incorrect](#my-stitching-results-look-incorrect)
  1. [MIST Stage Actuator Movement Model](#mist-stage-actuator-movement-model)
  2. [Advanced MIST Parameters](#advanced-mist-parameters)
  3. [Input Image Issues](#input-image-issues)
5. [What if the output stitched image is too big to be saved](#what-if-the-output-stitched-image-is-too-big-to-be-saved)
6. [The FFTW version does not work](#the-fftw-version-does-not-work)
  1. [Windows](#windows)
  2. [OSX](#osx)
  3. [Linux](#linux)
7. [My stitching performance is not good](#my-stitching-performance-is-not-good)
8. [I have a GPU in my machine but it is not showing up](#i-have-a-gpu-in-my-machine-but-it-is-not-showing-up)
9. [How to stitch from metadata](#how-to-stitch-from-metadata)
10. [Stitching time-slices or multiple channels](#stitching-time-slices-or-multiple-channels)
  1. [Time-slices](#time-slices)
  2. [Multiple channels](#multiple-channels)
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
* Dataset One has a sequence of 789 files
  * common name "Dataset01\_" 
  * with an 8 digit numbering \(ex. Dataset01_0000001.tif\)
  * Then a valid filename pattern is: "Dataset01\_00000{ppp}.tif"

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
In diagnosing any incorrect looking stitching result the first step is to ensure that the input parameters are correct. The easiest way to do this is by going to the MIST GUI Output tab and selecting **Preview Mosaic With No Overlap** for either the entire output grid or a subgrid. Using a subgrid reduces the time required to assemble the zero percent overlap mosaic. Once the zero percent overlap mosaic has been created, visually ensure that the image grid looks properly organized. Check for corresponding image features between regions that should overlap. Common errors include an incorrect **Starting Point**, **Direction**, **Grid Width**, or **Grid Height** when defining the image grid.

If the input parameters defining the image grid look correct, ensure that the image grid you are trying to stitch conforms to the assumptions MIST requires in order to perform stitching.

####MIST Image Grid Assumptions
The sample being imaged is mounted on a motorized stage and moves with respect to the optical column in the XY-plane. The microscope is then programmed to scan the XY-plane and repeatedly acquire image tiles, partial pictures of the plate, to form an image grid. The image tiles are arranged in a rectangular grid and overlap with each other to provide full coverage of the plate. We further restrict the problem by specifying that the overlaps between images must be approximately constant in the horizontal direction and approximately constant in the vertical direction. 


The image tiles are arranged in a rectangular grid and overlap with each other to provide full coverage of the sample being imaged. We further restrict the problem by specifying that the overlaps between images must be approximately constant in the horizontal direction and approximately constant in the vertical direction. For example, the overlap between each image tile and its northern neighbor should be 10% &plusmn; 5%. The percent overlap uncertainty (5% in this example) is a user defined parameter with a default value of 5%. The uncertainty allows for errors in the stage movement.

####MIST Stage Actuator Movement Model
A motorized mechanical XY-Stage is used to move a sample with respect to the microscope's optical imaging system. This movement is done by two independent stepper motor linear actuators, one for each direction.

It is important to understand the mechanical limitations of a stepper motor linear actuator mainly with regards to its accuracy and repeatability.

**Accuracy**: Actuator motion can only be as true as the mechanical components permit. The accuracy is the actuator's ability to provide precise increments of motion along its axis. In a mechanical system, this primarily concerns the lead screw as well as the feedback device (encoder, linear scale etc.). Lead accuracy of the screw, resolution of encoders, and ability of the controller must combine to produce the desired accuracy. In most microscopes the accuracy is very high and can be calibrated.

**Repeatability**: Repeatability is the ability of a device to reach a specific location multiple times. It does not take into account the trueness of the position but rather the ability to go back to that position. Many times the actuator will follow a slightly bowed or twisted path due to imperfect construction. The repeatability is the measure of uncertainty relative to a given actuator movement. The repeatability cannot be calibrated, but it can be measured for any microscope stage. Each time the stage controller requests a position value, the actual resulting position is within repeatability of the requested value.

In a grid tiling, the positions (x,y), that the stage will go to, have an uncertainty equal to the stage repeatability (x &plusmn; r,y &plusmn; r). However, translations (dx,dy) computed in the vertical or horizontal directions between consecutive tiles are differences between respective positions. Thus, the uncertainty on the computed translation values is 2*repeatability (dx &plusmn; 2r,dy &plusmn; 2r).

When computing vertical translations between two consecutive tiles, the dx and dy components will correspond to the projection of the stage displacement on the camera coordinate systems (which might have a fixed rotational angle) with an uncertainty equal to 2*repeatability. We use this information to estimate the stage repeatability from the computed translations.


####Advanced MIST Parameters
If the input parameters are correct and the image grid being stitched conforms to the expectations, then there are several advanced parameters that can be used to control the stitching.

Under the Advanced tab of the MIST GUI there are two types of parameters, those tied to the **Stitching Program** type (Auto, Java, FFTW, CUDA), and those that control how the stitching algorithm operates. The parameters tied to the **Stitching Program** type change based on which program type is selected and are used exclusively to control runtime details of how those techniques execute; no algorithm controls are found under the **Stitching Program** type options.

The advanced parameters that control how the MIST algorithm operates are: (**Number of FFT Peaks**, **Stage Repeatability**, **Horizontal Overlap**, **Vertical Overlap**, **Overlap Uncertainty**). Of these three (**Horizontal Overlap**, **Vertical Overlap**, **Overlap Uncertainty**) are concerned with the organization of the image grid. The that control how the image grid is organized are the first ones to experiment with in trying to correct a bad stitching result. The **Horizontal Overlap** defines the overlap expected between image tiles that are horizontally adjacent. The **Vertical Overlap** defines the overlap expected between image tiles that are vertically adjacent. The **Overlap Uncertainty** defines the amount of error allowed in the overlap between image tiles. This value is set to 5% by default. Generally this value should be altered last of any of the advanced parameters as it can only improve the stitching results when the overlaps between image tiles vary greatly. As you increase the **Overlap Uncertainty** the range filtering performed on the translations considers more translations valid, which will help the stitching if the image overlaps are variable, but will harm the stitching result if the image overlaps are consistent.

If adjusting the image grid control parameters (**Horizontal Overlap**, **Vertical Overlap**) has not fixed the stitching problem then there are two more advanced parameters to try. The **Number of FFT Peaks** determines how many peaks the PCIAM pairwise image stitching algorithm will test looking for the best normalized cross correlation value. In other words, it will control how many potential translations MIST will test searching for the best. As you increase the number of peaks the time required to stitch increases drastically. The **Stage Repeatability** controls both the translation range filtering size and the search space size for the translation optimization hill climbing. The **Stage Repeatability** is measured in pixels. This value should be tied to the mechanical repeatability of the XY-stage used to acquire the image grid. MIST will compute a repeatability estimate from the translations as part of stitching, but the estimate cannot be correct in all cases. If MIST estimates a very large repeatability it might be advisable to limit that to something less than 25 or so. Conversely, if the computed stage repeatability is extremely low, it might help to increase it allowing MIST to search a slightly larger space trying to find the optimal translations. The mechanical stages the developers tested with had mechanical repeatability values of 1-5 pixels. See [MIST Stage Actuator Movement Model](#mist-stage-actuator-movement-model) for more details about the **Stage Repeatability**.


####Input Image Issues
If trying several different combinations of advanced parameters has not been able to fix the stitching there might be something about the input images themselves that MIST struggles with.

When testing the algorithm the developers encountered a test case where the background the images was almost pure Gaussian noise. Normalized cross correlation, the error metric MIST uses to quantify the similarity of two images given a translations, is not robust against high levels of image noise. To stitch this example the developers had to run the images through a preprocessing median filter, stitch the filtered images to generate the global positions file, and then used MIST's assemble from metadata option to use the global positions computed on the filtered images to assemble the original unfiltered images into a stitched image.

The other major input image issue encountered during testing was a lack of features in the overlap between images. For example, if two images overlap by 10% and there is nothing but smooth background in the overlap region then the stitching algorithm is going to have trouble aligning those two images. There needs to be useful features in the overlapping region for the stitching to align the images. 

The developers are interested in problematic data sets. Issues with stitching can be submitted to nist-mist@nist.gov or [MIST Github Issues Page](https://github.com/NIST-ISG/MIST/issues).


***
##What if the output stitched image is too big to be saved
MIST is written in Java which has a maximum size for any array. The ImageJ image writer that MIST uses a Java array to store the pixel data which imposes the limit on the size of images that can be saved. If the number of pixels in the output stitched image exceeds 2147483647 (2<sup>31</sup>-1) then the stitched image cannot be saved. In other words, the image height in pixels multiplied by the image width in pixels must be less than 2147483647.

If the resulting stitched image cannot be saved using MIST there are two ways to get around this. The first is to stitch a sub-gid using the sub-grid options tab. This will stitch a smaller region and if that sub-region is smaller than the maximum pixel count for an image to be saved then MIST can save the image. The other option is to stitch the full grid without saving or displaying the resulting stitched image. This will allow MIST to stitch the images and generate the global positions metadata file which contains the global positions of every image in the grid. This file then can be parsed and assembled using another software package.


***
##I installed the CUDA toolkit, but I am getting a CUDA Exception
Installing the CUDA toolkit might require a restart after the installation completes. If you attempt to run the MIST CUDA stitching before performing the restart you might get a CUDA initialization error. If this happens restart your machine to allow the CUDA device to be initialized when MIST starts.

Alternatively, ensure that you have the correct version of the CUDA toolkit installed. See the [Install Guide](https://github.com/NIST-ISG/MIST/wiki/Install-Guide) for details.


***
##The FFTW version does not work
If the FFTW **Stitching Program** type does not work the most likely reason is MIST cannot find the required library file. FFTW uses compiled native libraries to perform fast Fourier Transforms. Without these native libraries the FFTW version cannot run. 

####Windows
If you are running Windows the correct FFTW library file should have been included with the plugin installation. To confirm this navigate to the folder where Fiji is installed. Then confirm the file "libfftw3.dll" exists in the path "lib" >> "fftw" in the directory Fiji is installed. The file might not be named exactly "libfftw3.dll", however it will always end in ".dll". If that file exists then confirm that MIST is pointing at that location in the advanced parameters tab. Open MIST, select the Advanced tab, select the FFTW **Stitching Program** type. At this point you should see **CPU Worker Threads**, **FFTW Plan Type**, **Save Plan**, **Load Plan**, and importantly **FFTW Library File**. The **FFTW Library File** should contain the path to the "libfftw3.dll" file you confirmed exists. Ensure the path does not just point to the correct folder, make sure that it points right at the library file. For example, "C:\\Fiji.app\\lib\\fftw\\libfftw3.dll".

####OSX
If you are running OSX (Mac) then you must install FFTW before you are able to use the FFTW **Stitching Program** type. See the FFTW [installation guide](https://github.com/NIST-ISG/MIST/wiki/Install-Guide) for instructions on how to install FFTW.

Once FFTW in installed ensure that the **FFTW Library File** parameter under the MIST Advanced parameters tab points to the location where FFTW was installed. The library file should end with ".dylib". The default location for the FFTW library is in "/usr/local/lib". 

#### Linux
If you are running Linux then you must install FFTW before you are able to use the FFTW Stitching Program type. See the FFTW [installation guide](https://github.com/NIST-ISG/MIST/wiki/Install-Guide) for instructions on how to install FFTW.

Once FFTW in installed ensure that the "FFTW Library File" parameter under the MIST advanced parameters tab points to the location where FFTW was installed. The library file should end with ".so". The default location for the FFTW library is in "/usr/local/lib". 


***
##My stitching performance is not good
There are many factors that can impact the performance of the MIST stitching. The largest factor in the stitching performance is where the images are located. The expected case is that the relevant images are stored on a local internal hard drive on the computer performing the stitching.

Other image source options are included here ranked from slowest to fastest.
-Network hard drive connected using LAN (Ethernet)
-Any external drive connected using USB
  -USB 3.0 (the blue connector) is faster than USB 2.0
-Local hard drive
-Local SSD

The locality of the input image data is a very important factor for stitching performance because each image tile needs to be read at least once, and reading from disk is a slow operation. If the input images are not local, the read time will dominate the stitching run time.

If the input images are stored on a local disk, the next performance bottleneck is a lack of system memory. If the computer performing the stitching does not have enough memory to hold all image tiles in memory, tiles will be release and re-read as required slowing down the computation. When possible MIST will trade memory usage for compute time, increasing the required memory to lower the compute time. This means that MIST will still be able to stitch your data even with low memory, it will just be slow. If more memory is available MIST will take advantage of it. The ideal case is when the computer has enough memory to store all image tiles in memory to allow MIST to read each image tile once and only once.

If memory is not an issue then the next bottleneck is the CPU. Modern CPUs often have many cores and it might take several threads of compute work to saturate the CPU. MIST has an advanced parameter that controls how many **CPU Worker Threads** are used. By default this value is set to the number of cores available on the computer running MIST in an attempt to saturate the CPU by providing it enough work. Increasing the number of **CPU Worker Threads** beyond the default is strongly discouraged. The number of **CPU Worker Threads** should only be used to artificially throttle the CPU.

If the fully saturated CPU is not providing the performance you require a GPU can be added to accelerate the MIST stitching computation. One of the MIST **Stitching Program** types is CUDA, which utilizes an NVidia GPU to accelerate the computation. The GPU needs to be CUDA compute capable 2.0 or greater. Also only NVidia GPUs will work as MIST relies on the CUDA toolkit which only works with NVidia GPUs. It is recommended that any GPUs have at least 1GB of graphics memory, but the actual required memory depends on the size of the image grid. For larger grids, 2GB or 4GB of graphics memory might be required. See the question [MIST encountered an Out of Memory problem](#mist-encountered-an-out-of-memory-problem), specifically the [CUDA Version](#cuda-version) subsection for details on the GPU memory required.


***
##I have a GPU in my machine but it is not showing up
Under the MIST Advanced parameters tab select the CUDA **Stitching Program** type. Press the button labeled **Execute Device Query** to call the CUDA device query and find which GPUs the CUDA system can find connected. If you expect to see a GPU which does not show up, check that you have the proper version of the CUDA toolkit is installed. See [CUDA Install Guide](https://github.com/NIST-ISG/MIST/wiki/Install-Guide) for directions on how to install the CUDA toolkit version that is required. If the proper toolkit is installed and the GPU does not show up, the GPU might not have the required compute capability, or it might not operate with CUDA in the manner MIST is expecting. Debugging GPU compatibility is beyond the scope of this FAQ.


***
##How to stitch from metadata
To stitch from metadata there must be a previous execution of MIST that generated the metadata the current stitching will use. In the previous run, MIST output several metadata files into the directory indicated by the **Metadata Directory** specified in the Output GUI tab. To setup the new stitching from metadata, enter the image grid information into the MIST Input GUI tab. Turn the **Assemble From Metadata** checkbox on. In the Output MIST GUI tab enter the filepath to the directory holding the metadata files from which to stitch into the **Metadata Directory** option box. If you don't want to overwrite the previous run, change the output **Filename Prefix** so that the image about to be created is named differently than the previous one. Alternately, the **Output Directory** and **Metadata Directory** can differ from the previous run of MIST as long as you copy the global positions text file from the previous run **Metadata Directory** into the current run **Metadata Directory**.


***
##Stitching time-slices or multiple channels
MIST is designed to stitch 2D image grid datasets. It does not address volumetric or 3D stitching which requires a system to identify and correlate features across a third dimension. However, MIST has the facility for handling time-series data as a sequence of independent datasets. This ability to iterate over a series of independent image grids enables both time-lapse stitching, as well as z-stack stitching. Since each stitched image grid is independent, MIST does not care whether it is iterating over time-slices, or z-stacks.

####Time-slices
To control time-lapse (z-stack) stitching an extra special format character needs to be added to the filename pattern to tell MIST where in the image filenames the time-slice number is. This new special character follows all of the rules laid out in the question: [My image filename pattern does not work](#my-image-filename-pattern-does-not-work). The special text for the time-slice is "{ttt}". If MIST finds one or more "t" characters between curly braces when parsing the **Filename Pattern** it will know to look for time-slices. To control which time-slices are stitched there is a field in the Input tab of the MIST GUI called **Timeslices** which takes a comma separated list and/or number range to specify the time-slice numbers you want MIST to stitch. For example, the **Timeslices** input could be "1-25,35,45" which would stitch timeslices 1 through 25, 35, and 45. Two example **Filename Pattern**s with the time-slice special characters are "Img\_row{rrr}\_col{ccc}\_time{ttt}.tif" and "Img\_pos{ppp}\_time{ttt}.tif".

Anytime the concept time-slices was used here it can be replaced with z-slices, or any other independent set of image girds.

####Multiple channels
MIST does not current support the direct stitching of multiple image channels. However, by taking advantage of the assemble from metadata functionality one can perform the same task. If you have a dataset with two channels that you want to stitch, first select which channel to use for stitching. Setup and run MIST for this channel. To assemble the second channel using the same translations the first channel generated, re-launch MIST. In the input tab update the **Filename Pattern** to reflect the second channel. Select **Assemble From Metadata**. In the output tab keep the same **Output Directory** and **Metadata Directory**. Change the output filename prefix to something different than what was used for the first channel. Select **Begin Stitching** and MIST will use the global positions file it finds in the **Metadata Directory** to assemble the new channel into a stitched image. So long as the **filename Prefix** is different per channel there should be no name conflicts.

The global positions metadata file is what MIST uses to assemble from metadata. If you want to put each channel into a different **Output Directory** and **Metadata Directory**, simply ensure that you have copied the global positions text file into the **Metadata Directory** of the channel you are trying to assemble from metadata.


***
##Submitting issue or bug report
The code for MIST is being stored and managed on Github which has the functionality to report and track issues. To report a bug go to the [MIST Github page](https://github.com/NIST-ISG/MIST) and select "Issues" on the right hand side of the page. Or go directly to the [Issues page](https://github.com/NIST-ISG/MIST/issues). To create a new issue select the green "New Issue" button on the top right side of the page.

When posting in issue please be as specific as you can and if possible include the following data generated by MIST from the stitching experiment that encountered the error.

-The contents of the Log window in Fiji.
  -The easiest to do by clicking the menu option "File" >> "Save As" on the Log window.
-The relevant metadata files
  -statistics file (important)
  -global positions file
  -relative positions file
  -relative positions no optimization file


If you have questions or issues regarding MIST feel free to email the developers at nist-mist@nist.gov.
