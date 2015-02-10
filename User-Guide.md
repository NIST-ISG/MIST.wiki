# Fiji Plugin User Guide

## Contents
1. [Launching MIST](#launching-mist)
2. [MIST Graphical User Interface](#mist-graphical-user-interface)
  1. [Input Parameters](#input-parameters)
  2. [Output Parameters](#output-parameters)
  3. [Subgrid Parameters](#subgrid-parameters)
  4. [Advanced Parameters (optional)](#advanced-parameters-(optional))
    1. [JavaExecution](#java-execution)
    2. [FFTW Execution](#fftw-execution)
    3. [CUDA Execution](#cuda-execution)
3. [Stitching Status Frame](#stitching-status-frame)

### Launching MIST

Start Fiji. The plugin is located in the menu: _Plugins >> Stitching >> MIST_

### MIST Graphical User Interface

The MIST plugin consists of five tabs. Three of the tabs contain optional/advanced parameters. Below, we outline each tab and discuss all the available parameters for each tab. All options labeled with an * are required in order to start stitching. Each tab contains a ? icon. Clicking this icon will take you to a local copy of this documentation.

#### Input Parameters
![](https://github.com/NIST-ISG/MIST/blob/master/screenshots/InputWindow.png)

**Save Params** Button - Saves all parameters in MIST to a file.

**Begin Stitching** Button - Launches the stitching experiment.

**Load Params** Button - Loads parameters from a file. Note: _Supports loading the statistics file that is generated after each experiment._

\* **File Pattern Type** - Used to specify the type of file pattern. Possible options: **Sequential** and **Row-Column**.

\* **File Pattern** - Used to load images from a directory. Changes based on the **File Pattern Type**
* If the **File Pattern Type** = **Sequential**, then the **File Pattern** expects sequential style numbering.

        Example 1: Img_pos0001_c01.tif = Img_pos{pppp}_c01.tif
        Examples 2: Img_pos001_time001.tif = Img_pos{ppp}_time{ttt}.tif
        {ppp} - Special text that represents position numbering between 0 and 999. Increase the number of p's to represent larger numbers.
        {ttt} - Special text that represents timeslice number between 0 and 999. Each value of {ttt} will be stitched independently. Increase the number of t's to represent larger numbers. Specifying time slices is optional.

* If the **File Pattern Type** = **Row-Column**, then the **File Pattern** expects row-column style numbering.

        Example 1: Img_r1_c1.tif = Img_r{r}_c{c}.tif
        Example 2: Img_row01_col01_time01.tif = Img_row{rr}_col{cc}_time{tt}.tif
        {rr} - Special text for row numbering between 0 and 99. Increase the number of r's to represent larger numbers.
        {cc} - Special text for column numbering between 0 and 99. Increase the number of c's to represent larger numbers.
        {ttt} - Special text that represents timeslice number between 0 and 999. Each value of {ttt} will be stitched independently. Increase the number of t's to represent larger numbers. Specifying time slices is optional.

\* **Image Directory** - The directory where the source images are located. Select browse to open a directory browser.

\* **Starting Point** - The starting point of the microscope scan. Possible options: **Upper Left**, **Upper Right**, **Lower Left**, and **Lower Right**.

\* **Direction** - The direction the microscope moves. Possible options: **Vertical Combing**, **Vertical Continuous**, **Horizontal Combing**, and **Horizontal Continuous**.

**Assemble from metadata** - Generates the image mosaic using metadata from a previous run. **Important**:_You must specify the metadata directory in the [output tab](#output-parameters) to refer to the metadata directory of your previous run._

\* **Grid Width** - The number of images in a row (The number of columns, the width of the image grid)

\* **Grid Height** - The number of images in a column. (The number of rows, the height of the image grid)

**Timeslices** - The number of timeslices to stitch. Leave this field blank to stitch all timeslices. To stitch timeslices you must add the spcial format text **{ttt}** to the **File Pattern**. This input supports a comma separated list and/or a range using a '-'.
         Example: 1-25,35,45 = stitches timeslices 1 through 25, 35, and 45.

#### Output Parameters
![](https://github.com/NIST-ISG/MIST/blob/master/screenshots/OutputWindow.png)

**Use Image Directory as Output Directory** - Sets the output directory to be the same as the input directory.

**Output Directory** - Specifies the location to save images and run statistics.

Files that are saved:
* **{namePrefix}**stitched-**{#}**.tiff
* **{namePrefix}**statistics.txt

        {namePrefix} - the prefix used in **Filename Prefix**
        {#} - The timeslice number (0 if no timeslices are used)

**Filename Prefix** - The prefix given to output files.

**Metadata Directory** - The directory where metadata is written.

Files that are saved:
* global-positions-{#}.txt
* relative-positions-{#}.txt
* relative-positions-no-optimization-{#}.txt
* hillclimb-startings-positions-{#}.txt

        {#} - The timeslice number (0 if no timeslices are used)

**Blending mode** - Selects the blending mode to be used for computing the mosaic image.
Blending Types:
* Overlay - Choose only one pixel from overlapping pixels based on highest accuracy
* Linear - Smoothly alters the intensity of the overlapping area between images. Smoothness is determined by alpha. Value should be between (0, 5]
* Average - Computes the average intensity

**Warning:**: _RGB images may cause out of memory issues for linear and average blending. When generating the mosaic of RBG images it is recommended to use overlay images._

**Display Stitched Image** - Opens the blended image mosaic into Fiji.

**Save Full Stitched Image** - Writes the blended image mosaic to the **Output Directory**.

**Update** Button - Updates the estimated stitched image file size.

**Preview Mosaic With No Overlap** - Opens the image mosaic into Fiji assuming 0% overlap.

**Warning**: _Large image grids can cause out of memory errors. If the number of pixels in the image exceeds 2147483647, then the image must be exported using an alternative method. (imagePixelWidth*imagePixelHeight < 2147483647)_

#### Subgrid Parameters
![](https://github.com/NIST-ISG/MIST/blob/master/screenshots/SubgridWindow.png)

**Use full grid** - Updates the subgrid to use the full grid of images.

**Start Col** - The start column for the subgrid.

**Start Row** - The start row for the subgrid.

**Extent Width**- The width for the subgrid.

**Extent Height** - The height for the subgrid.

#### Advanced Parameters (optional)
![](https://github.com/NIST-ISG/MIST/blob/master/screenshots/AdvancedWindow.png)

**Number of FFT Peaks** - Specifies the number of peaks to check when computing the phase correlation image alignment method. We have determined that modifying this value can yield more accurate pre-optimization displacements. This value should not exceed 10. (Default: 2)

**Stage Repeatability** - Sets the stage repeatability variable when computing the global optimization. This value is used to represent the repeatability of the microscope stage movement. It is used for determining the search space of the hill climbing algorithm.

**Horizontal overlap** - Sets the horizontal overlap variable when computing the global optimization. This value is used to filter translations as good or bad. Good translations are used to identify the optimal starting position for the hill climbing algorithm. Setting this value can improve the accuracy of the image mosaic.

**Vertical overlap** - Sets the vertical overlap variable when computing the global optimization. This value is used to filter translations as good or bad. Good translations are used to identify the optimal starting position for the hill climbing algorithm. Setting this value can improve the accuracy of the image mosaic.

**Overlap uncertainty** - Sets the overlap uncertainty variable when computing the global optimization. This value is used to specify the range when filtering translations as good or bad. It is used in conjunction with the horizontal and vertical overlap variables.

**Stitching Program** - Selects which type of program to execute. 
* Auto - Determine which program to use. First checks if FFTW is available, if it is not then it falls back to Java.
* Java - Uses the pure java implementation. This version uses single precision values, but is not as accurate as FFTW and CUDA.
* FFTW - Uses FFTW libraries.
* CUDA - Uses NVIDIA CUDA GPUs.

##### Java Execution
##### FFTW Execution
##### CUDA Execution
#### Help
### Stitching Status Frame




\* - required in order to start stitching