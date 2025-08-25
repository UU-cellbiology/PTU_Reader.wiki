## How to run the plugin

1. Click _PTU_Reader_ line in ImageJ's Plugins menu.  
2. In the "Open File" dialog, choose the file with (ptu/pt3) extension to load.
3. The plugin will read the file header and provide you with the following options:
<img width="407" height="460" alt="Load parameters dialog" src="https://github.com/user-attachments/assets/345ba202-7e40-4c0f-8aaf-bb4b1d86ce80" />

4. The first two checkboxes specify the stacks output (see below).
5. FLIM data is often acquired over multiple time frames (images).   
The total number of frames in the opened file is shown at the top of the dialog.   
The "Output" option allows you to choose if you want to join all data from all frames together,  
or you want to bin them with a frame bin size specified below. 
6. In the field below, you can limit loaded data to a specific frame range.  
7. In the [FastLifetime](https://github.com/UU-cellbiology/PTU_Reader/wiki/What-is-FastLifetime%3F) image/stack output, you can force negative values to become zero.

## Intensity and FastLifetime stacks  
If this option is selected, for each channel present in the PTU file  
the plugin will generate two 32-bit stacks:   
- one with an "Intensity" suffix, containing all accumulated photons.  
The intensity values are equal to the photon number at the pixel location.  
Basically, it is a regular confocal picture with lifetime info kind of discarded.  
- and an image/stack with "[FastLifetime](https://github.com/UU-cellbiology/PTU_Reader/wiki/What-is-FastLifetime%3F)" suffix,  
containing averaged and IRF corrected lifetime in **nanoseconds**.  

Depending on the binning/range options, these could be stacks or images.  

## Lifetime raw stack   
In this stack Z-axis corresponds to the "looped" laser repetition time. 
The span of the whole Z-stack corresponds to the time interval between the laser pulses.  
It is usually defined by the laser repetition frequency (20, 40 or 80 MHz, etc).  
The time difference between two adjacent frames is equal to   
the time resolution of the detector (stored in _MeasDesc_Resolution_ metadata field).   
It is automatically written by the plugin into Z Voxel depth in nanoseconds (ns), see _Image_->_Properties..._  
If you chose the "Output: Load Binned" option,   
the time axis of the stack will reflect the binned frames of the acquisition.  
The intensity of a pixel is equal to the number of photons that arrived  
at the moment of the corresponding Z-frame.    
To observe a FLIM decay curve of some image area, you can select an ROI   
and run _Image->Stacks->Plot Z-axis profile_, for example:  
<img width="893" height="381" alt="plot_profile" src="https://github.com/user-attachments/assets/6784bfc3-2136-47a7-b080-212c2a0af863" />  

By double-clicking on the plot's Y axis, you can change it to a log scale (Log Y Axis) 
and after activating "Live", inspect FLIM curves around the image.   

![ezgif-815d1ee921decb](https://github.com/user-attachments/assets/8f710015-d55a-41e8-b619-c28e8f3e8bab)  

These curves (or, in general, data from the stack) can be used for FLIM curve fitting  
in some other software.    
Or the full stack can be directly explored and analyzed in [FLIMJ](https://imagej.net/plugins/flimj/). 

