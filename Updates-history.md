## 0.2.2.
(2026.03)

- added support (+dialog) for bidirectional scanning (per frame and per line), thanks to Sylvia Desissaire feedback.

## 0.2.1 
(2026.01)
- added check for the measurements submode (only image supported);
- fixed some record types logic;
- scijava pom version bump to 42.0.0.

## 0.2.0 
(2025.08) breaking
- reduced total reading times of the data segment from 3 (parameters/intensity/lifetimes) to just 2 (parameters/intensity + lifetime);
- major code refactoring and cleaning up;
- output of the lifetime in nanoseconds now. Added corresponding images metadata;
- added estimation of IRF mean time and the plugin outputs "fast" lifetime (IRF corrected) rather than just average, similar to SymPhoTime and other software ;
- wiki and docs update;

## 0.1.0 
(2024.11) breaking
-  Fixed loading of the first line error. 
- Performed mavenization of the whole project.

## 0.0.9 
(2020.11) 
- Thanks to Robert Hauschild feedback, corrected PT3 file format reading issues (actually it was diabled before). 
- Added version number to the plugin menu, next to its name.

## 0.0.8 
(2020.09) 
- Thanks to Emma Wilson feedback, corrected some HydraHarp/TimeHarp260 T3 file format issues. 
- Corrected channel names in the exported stack.

## 0.0.7 
(2019.02) 
- Thanks to Marco Dalla Vecchia feedback, now HydraHarp/TimeHarp260 T3 file format is supported. 
- Plus plugin works correctly with multi-channel FLIM data. 
- The error of dtime=0 is fixed. 
- Added progress bar for initial data assessment.

## 0.0.6 
(2018.03) 
- Thanks to Tanja Kaufmann feedback, data reading is updated. Now there are two modes of reading, depending if the Frame marker is present.
- LineStart and LineStop marker values are read from the header. + WRAPAROUND value is changed to 65536.

## 0.0.5 
(2017.05) 
- Thanks to Shunsuke Takeda feedback, the error of "missing first frame" is eliminated.

## 0.0.4 
(2017.04) 
- Thanks to Bruno Scocozza feedback, frame marker bug during loading is fixed now. 
- "Frame range" and lifetime binning options are added.

## 0.0.2 
(2017.03) 
- File dialog changed to system default (now works on Mac, no need in java library).