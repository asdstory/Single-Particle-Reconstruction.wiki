# Figure 1. High level flowchart of RELION. 

(A) Operations and the real vs. Fourier spaces used during (B) image reconstruction in RELION. Micrograph
input and model setup use the CPU, while most subsequent processing steps have been adapted for accelerator hardware. The highlighted
orientation-dependent difference calculation is by far the most demanding task, and fully accelerated. Taking 2D slices out of (and setting them back
into) the reference transforms has also been accelerated at high gain. The inverse FFT operation has not yet been accelerated, but uses the CPU.