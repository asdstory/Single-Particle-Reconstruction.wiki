# Figure 1. High level flowchart of RELION. 
![](https://github.com/asdstory/Single-particle-cryo-EM-data-processing/blob/master/Figures/Fig%201%20High%20level%20flowchart%20of%20RELION.jpeg)

*Figure from Kimanius et al. eLife 2016;5:e18722. DOI: 10.7554/eLife.18722

(A) Operations and the real vs. Fourier spaces used during (B) image reconstruction in RELION. Micrograph
input and model setup use the CPU, while most subsequent processing steps have been adapted for accelerator hardware. The highlighted
orientation-dependent difference calculation is by far the most demanding task, and fully accelerated. Taking 2D slices out of (and setting them back
into) the reference transforms has also been accelerated at high gain. The inverse FFT operation has not yet been accelerated, but uses the CPU.