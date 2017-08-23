# LMGS Help

## How to run
"cspm_lmgs.m" is a MATLAB mfile that implements LMGS detrending, within SPM software. The function uses SPM utilities to read and write nifti files, so SPM must be on the path. Starting SPM adds those utilities to the path. 

Batch and interactive modes are available. 
To run in interactive mode, start SPM, go to the folder with cspm_lmgs.m is location (or save that file in the spm folder), and run:
cspm_lmgs
See help cspm_lmgs for batch usage.

## Reference
The following paper describes the method in detail: A method for removal of global effects from fMRI time series Paul M. Macey, Katherine E. Macey, Rajesh Kumar and Ronald M. Harper Neuroimage, Volume 22, Issue 1, May 2004, Pages 360-366
http://www.ncbi.nlm.nih.gov/pubmed/15110027

## SPM
http://www.fil.ion.ucl.ac.uk/spm/

## Notes
This repository was migrated from Google Code (https://code.google.com/archive/p/lmgs4spm/) 23rd August 2017.
The prefix "cspm" is short for "custom SPM."