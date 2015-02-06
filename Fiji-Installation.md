# MIST Fiji Plugin Installation

Installing the plugin into [Fiji](http://fiji.sc/Fiji) is simplified using Fiji's update site manager. If the machine is not configured for the network then please refer to the manual installation.


### Update Site Installation

1. Open Fiji
2. Help >> Update Fiji
3. Manage update sites
4. Activate **MIST** by selecting check box
5. Close and Apply Changes
6. Plugin is installed in Plugin >> Stitching >> MIST

### Manual Installation

1. Download the latest version of the MIST plugin from [LINK TO ZIP]
2. Extract the contents of the zip file into your Fiji.app folder
3. Restart Fiji
4. Plugin is installed in Plugins >> Stitching >> MIST


# FFTW Installation
FFTW (Fastest Fourer Transform in the West, http://fftw.org ) is a C implementation out of MIT that computes the Discrete Fourier transform. The plugin loads the library at run-time and uses the high performance FFTW functions in Java.

Currently only 64-bit operating systems are supported.

64-bit Windows systems should be able to run the FFTW version without additional setup.

## FFTW Installation on Unix (64-bit Mac OSX/Linux)

1. Download fftw-3.3.4.tar.gz from http://www.fftw.org/download.html
2. Extract source code to directory (tar xzvf fftw-3.3.4.tar.gz)
3. From a terminal locate source code and run the following commands:
> `./configure --enable-shared && make && sudo make install`
> 
> (If configure fails, you may need to install additional compilers and/or libraries to complete the installation)

4. Launch the Fiji MIST plugin and specify the FFTW library file in the _Advanced Options_. (default location is in /usr/local/lib)
5. You should now be able to launch MIST using FFTW

# CUDA Installation

CUDA is the Compute Unified Device Architecture and is a language developed by NVIDIA. IT is used to execute code on NVIDIA GPUs to obtain high performance. In order to use this library you need to have an NVIDIA GPU installed on your system and have the CUDA toolkit version 5.5.

This version is only supported by 64-bit operating systems.

### CUDA Toolkit installation on Windows

1. Download CUDA toolkit v5.5 for the appropriate version of Windows 64-bit [CUDA Toolkit 5.5 Windows](https://developer.nvidia.com/cuda-toolkit-55-archive)
2. Launch the executable and complete the installation
3. Restart/Open Fiji
4. CUDA option should be available in the MIST plugin.

### CUDA Toolkit installation on Mac OSX
1. Download CUDA toolkit v5.5 for the appropriate version of Mac OSX 64-bit: [CUDA Toolkit 5.5 Mac](https://developer.nvidia.com/cuda-toolkit-55-archive)
2. Follow the instructions found here: [Toolkit MacOSX installation guide](http://docs.nvidia.com/cuda/cuda-getting-started-guide-for-mac-os-x/index.html#axzz34MbYZuma)
3. Restart/Open Fiji
4. CUDA option should be available in the MIST plugin.

### CUDA Toolkit installation on Linux
1. Download CUDA toolkit v5.5 for the appropriate version of Linux 64-bit [CUDA Toolkit 5.5 Linux](https://developer.nvidia.com/cuda-toolkit-55-archive)
2. Follow the instructions found here: [Toolkit Linux installation guide](http://docs.nvidia.com/cuda/cuda-getting-started-guide-for-linux/index.html#axzz34MbYZuma)
3. Restart/Open Fiji
4. CUDA option should be available in the MIST plugin.