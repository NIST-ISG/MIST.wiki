# MIST Plugin Installation

Installing the plugin into [Fiji](http://fiji.sc/Fiji) is simplified using Fiji's update site manager. If the machine is not configured for the network then please refer to the [manual installation](#manual-installation).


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
2. Extract source code to directory (terminal command: "tar -xzvf fftw-3.3.4.tar.gz")
3. From a terminal locate source code and run the following commands to compile the 32bit and 64bit versions:

>         ./configure --enable-shared
>         make
>         sudo make install
>         ./configure --enable-float --enable-shared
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

1. NVIDIA GPU installed on your system (compute capability 3.0 or better, equivalent to Kepler architecture or newer)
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
