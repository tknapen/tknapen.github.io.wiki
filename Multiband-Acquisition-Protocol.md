# Protocol 7T whole-brain multiband scanning

## If you scan at the beginning of the day:
* Switch all cables from ‘Release 5 classic’ to ‘Release 3 classic’ computer (in Philips cabinet)
* Shut down scanner software if running.
* Login with username & password: gyrotest (or MRservice:MRService)
* Patch the scanner with the gyrotools multiband patch 
(found in g:\site\availablepatches\MULTIBAND_r321_7T\start_patch.pl)
* Wait until fully finished patching
* Start up scanner software when ‘Humidity of examination room’ msg appeared in logd
* Select protocol from VU/TomasKnapen/PRF folder, or other if appropriate

## Participant installation
### Before participant comes in:
* New paper on table 
* Replace mirror
* Install eye tracker (for illustration see bottom of file)
* Tape secure all cables (but not yet camera and illuminator)
* Plug in breathing apparatus and physiology transmitter ((re)place battery)
* Put earplugs, hairnet on table
* Lay down the soft bands for button box / breathing apparatus

* Then call participant to come in and (in this order):
* Have participant put in plugs + hairnet
* Put participant in position using
* Leg support
* Neck support
* Air filled cushions on lateral sides of head, or helmet...
* Adjust mirror position
* Close transmit coil and adjust camera + illuminator
* Calibrate eye tracker
* When in correct position, tape secure eye tracker + illuminator

## Install:

1. Breathing apparatus
2. Alarm bell
3. Button boxes
4. Heart rate monitor (metal box can be positioned near feet)

Then position participant in scanner using either the scanline or manual positioning. When doing this manually, the ridge of the bed separating the bed part to the physiology connector part should line up with the ridge dividing the bed base from the scanner bore


At this point the eye tracker has been put into position, and the participant has been put in the scanner. The following steps can be done concurrently with eye tracker calibration, participant instruction, titrating stimulus values, etc.

## In the console:

### First preps

* Select PPU+Resp for retroicor, check signal quality
* Perform first prep scans
* Survey 
* If _PU phase error_: 
    - Right mouse button on scan: Control parameter editor
    - Preparation tab
    - Pickup coil optimization (OFF)
    - Apply
    - Hide

### Shimming
* Run B0 mapping for shimming
* System->Advanced Tools -> Research -> PRIDEXS - Enable
* Close PRIDEXS window
* Start menu -> Shimtool
* Run E:\Export\PRIDE\shimtool\shimtool.pl
* Select Series from Intera - GYROSCAN
* Select B0 IMAGE file
* Start Smartshimming
* SD Corrected < 40 : OK
* Run Ref32 rfsp - the coil reference scan necessary for reconstruction of all further EPI scans
* Export this file (and all the others) for reconstruction on Aeneas, or the Spinoza server!
* Plan in epis -> TR should be fixed, but check TR that might change due to angulation!
* Make sure the curtain is closed
* For further scans, check the use of 3rd party shimming setting in setup. 
* Run ‘Viewer’, the single-band EPI scan that allows visualization of the image that the multiband scans will have only after reconstruction.

### For export of data:
    * Make sure the FTP drive is mapped (S:\)
    * If not:
    * Open command window (Start -> run -> type ‘cmd’)
    * Type ‘net use’, it will say that FTP in not available
    * Type ‘net use /delete *’
    * Go to G:\Site\SC and run connect-share.bat
    * This should map the FTP share (check by going to S:\), if not:
    * Open command window
    * Edit the connect-share.bat file to get the command (second line)
    * Directly enter this command in the command window
    * FTP share should now be available

## Important during scanning of experiment (continually):

### For all EPIs:
* Scan epi & topup
* Go to gyrotools export tool (Start -> Gyrotools - > gtPacknGo)

* Select Subject -> select *raw*, *log*, *physlog*
* Export Raw data to ftp server
* Delete file when nearing full database


### Between participants
* Swap batteries for Eye tracker and physio
* Drop export folder to S:\Dropbox\Visual7T

If you scan at the end of the day:
Switch all cables from ‘Release 3 classic’ to ‘Release 5 classic’ computer (in Philips cabinet)

## What to do with data:
* Download Raw data from ftp server (/data/projects/Visual7T/...) to Aeneas/Spinoza server
* Run conversion on Aeneas/Spinoza using CReconCL:
* Inputs for CReconCL: 
    * raw and lab file of the session’s reference scan
    * raw and lab file of the run’s EPI scan
* Find MB_PRF_convert.py in Slack, which automates the reconstruction of a whole session worth of multiband EPIs using CReconCL
* Then, use r2ascript.m MATLAB script for conversion of PAR/REC pairs to .nii.gz
