# Home

Welcome to **MIST** - the National Institute of Standards and Technology's Microscopy Image Stitching application, developed by the Information Technology Laboratory-Software and Systems Division at NIST Gaithersburg. 

This work concerns a highly Accurate Stitching with Minimized Uncertainty and Repeatability Optimization (ASMURO) method for large image collection. We developed a new and novel method for optimizing the translations computed by the phase-correlation method using the Fourier transform approach. This new method estimates the microscope stage repeatability from the computed translations of a gridded image tiles. It then optimizes all translation computation using Hill Climbing algorithm bounded to four times the stage repeatability. This minimizes the maximum uncertainty related to the translation computation for any pair of images.

This method is validated on large sparse images with reference dataset, generated for computing the stitching errors on the assembled mosaic.

The software contains a scalable hybrid CPU-GPU implementation that processes image sets at near interactive rates. The implementation scaled well with both image sizes and the number of CPU cores and GPU cards in a machine. To enable hybrid execution you must install the CUDA toolkit and have CUDA-enabled NVIDIA GPU card(s). See <Section to install CUDA> for detailed instructions.

# Quick Navigation

|About MIST|Installation Guide|User Guide|Technical Documenatation|
|----------------------------|----------------------------|----------------------------|----------------------------|
|[NIST MIST](https://isg.nist.gov/deepzoomweb/resources/csmet/pages/image_stitching/image_stitching.html) | [Link to Installation Guide]| [Link to User Guide] | [Link to Technical Documentation] |

1. Installation Guide
2. User Guide