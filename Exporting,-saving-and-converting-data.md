A scanning session is not finished until all the acquired data have been saved on aeneas' raw folder, in BIDS format. 

### What to do with fMRI data:
* Download Raw data from Spinoza ftp server (/data/projects/Visual7T/...) to Aeneas/Spinoza server
* Run conversion on Aeneas/Spinoza using Gyrotools CReconCL:
* Inputs for CReconCL: 
    * raw and lab file of the session’s reference scan
    * raw and lab file of the run’s EPI scan
* Find MB_PRF_convert.py in Slack, which automates the reconstruction of a whole session worth of multiband EPIs using CReconCL
* Then, use r2ascript.m MATLAB script for conversion of PAR/REC pairs to .nii.gz

### What to do with non-fMRI data:
_Copy:_
* Copy eye tracking and behavioural files to Aeneas raw folder.
* Copy physiology files to Aeneas raw folder

_Conversion:_
- Convert physiology files to .tsv.gz (not implemented yet)
- Convert eyetracking files to .tsv.gz (not systematically implemented yet)
- Convert behaviour to .tsv-.json documents

## What to do with all data:
* Document each run, and each session using .json files
* Convert all filenames to [BIDS format](http://bids.neuroimaging.io)
