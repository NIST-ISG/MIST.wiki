# Home

Welcome to **MIST** - the National Institute of Standards and Technology's Microscopy Image Stitching application, developed by the Information Technology Laboratory-Software and Systems Division at NIST Gaithersburg. 

This work concerns a highly Accurate Stitching with Minimized Uncertainty and Repeatability Optimization (ASMURO) method for large two dimensional image collections. We developed a new and novel method for optimizing the translations computed by the phase-correlation method using the Fourier transform approach. This new method estimates the microscope stage repeatability from the computed translations of a grid of image tiles. It then optimizes all translation computation using the Hill Climbing algorithm bounded to four times the stage repeatability. This minimizes the maximum uncertainty related to the translation computation for any pair of images.

This method is validated on large sparse images with reference datasets, generated for computing the stitching errors on the assembled mosaic.

The software contains a scalable hybrid CPU-GPU implementation that processes image sets at near interactive rates. The implementation scaled well with both image sizes and the number of CPU cores and GPU cards in a machine. To enable hybrid execution you must install the CUDA toolkit and have CUDA-enabled NVIDIA GPU card(s). See <Section to install CUDA> for detailed instructions.

# Quick Navigation

|[About MIST](https://isg.nist.gov/deepzoomweb/resources/csmet/pages/image_stitching/image_stitching.html)|[Installation Guide](https://github.com/NIST-ISG/MIST/wiki/Fiji-Installation)|User Guide|Technical Documenatation|
|----------------------------|----------------------------|----------------------------|----------------------------|




