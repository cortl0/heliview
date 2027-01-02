# Spatial Audio and HRTF

↑ [Interactive Systems and Simulation](../README.md)

## Child Nodes

* None

## Core Concepts

* **Head-Related Transfer Function (HRTF):** Frequency-dependent acoustic filter characterizing how a sound wave from a specific direction is diffracted and reflected by the listener's head, pinnae, and torso.

* **Binaural Localization Cues:** Interaural time differences (ITD), interaural level differences (ILD), and monaural spectral cues enabling full 3D sound perception over headphones.

* **Real-Time Convolution and Interpolation:** Convolving mono audio streams with head-related impulse responses (HRIR) and interpolating spatial filters smoothly during head motion.

* **SOFA (Spatially Oriented Format for Acoustics):** Standardized NetCDF/HDF5-based file format (AES69) for storing, exchanging, and querying measured or simulated HRTF datasets.

## Connections

* [Physics](/data/natural-sciences/physics/README.md) - Wave acoustics, diffraction, and room impulse propagation.

* [Mathematics](/data/formal-sciences/mathematics/README.md) - Fast Fourier Transform (FFT), discrete convolution, and spherical harmonics.

* [Sensation and Perception](/data/social-sciences-and-humanities/psychology-and-cognitive-science/cognitive-psychology/sensation-and-perception/README.md) - Psychoacoustics, auditory localization, and spatial perception.

## Search Anchors

* [Spatial audio binaural rendering and HRTF overview](?search=Spatial+audio+binaural+rendering+and+HRTF+overview)

* [HRTF convolution and binaural sound synthesis fundamentals](?search=HRTF+convolution+and+binaural+sound+synthesis+fundamentals)

* [SOFA Spatially Oriented Format for Acoustics AES69 specification](?search=SOFA+Spatially+Oriented+Format+for+Acoustics+AES69+specification)
