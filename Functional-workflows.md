This page is in continuation with the [anatomical workflow](https://github.com/tknapen/tknapen.github.io/wiki/Anatomical-workflows)'s page and seeks to provide an overview of the option you have for processing your functional data. The general idea is that we set up a sort of database sharing our data consisting predominantly of high-resolution (segmented) anatomical and functional data (at least pRF-mapping). This page is an attempt to streamline the way we process our data so we can easily share without questioning prior processing steps.

# Life after anatomical processing

## Problems with conversion

The package `dcm2niix` is a powerful tool to convert your raw files into nifti files. However, there are instances where this conversion might fail. An example is incomplete reconstruction at the scanner or that your data is split into multiple chunks. As of now, I know of those possible solutions:

1) Incomplete reconstruction: you can get around this by using the `r2a_gui` conversion method. Mind you, if your scan is aborted during a crucial part of the acquisition, the scan cannot be used. This software is also not as user-friendly as `dcm2niix`, but does the job.

2) Chunked output: One up and coming noise removal strategy is NORDIC. Here, the phase data is used to remove signal components that represent predominantly noise. I'm not too familiar with the specifications, but I do know that it increases tSNR by +25% without affecting pRF-estimates (I'm in the process of quantifying this more in detail). One problem is, however, that `dcm2niix` does not handle this phase data too well every time. It happens that it output segments of your EPI timecourse; chunks of the timeseries. This problem can be solved by reverting to an older version of `dcm2niix`, available on the Spinoza server in `/packages/mricrogl/20190902/Resources/dcm2niix`. This outputs the phase and magnitude images accordingly.

## fMRIprep

One super important development in reproducible fMRI-analyses has been the advent of fMRIprep. A lot has been written about it already, but I think we can all agree it's pretty awesome. Instead of praising it more, I'll share my experiences, code, and tips to get the maximum out of it. 

In the anatomical processing pipeline, we can iteratively run fMRIprep on the anatomical data after inserting our manual corrections. You can do this without taking into consideration the functional data by specifying the `--anat-only` flag. To run the anatomical workflows on your preprocessed functional data (rather than the anatomical image in your original `anat` folder), you can do the following: let's say my project directory is `/home/test/projects/my_project`, where i have `sub-01`, with `ses-1`, `anat`, and `func`. Generally, you'll use this path as root. However, if you have a preprocessed anatomical image in `/home/test/projects/my_project/derivatives/preproc_anat/sub-01/ses-1/anat/sub-01_desc_preproc_T1w.nii.gz`, then I can specify the root as `/home/test/projects/my_project/derivatives/preproc_anat`. The `anat` here is important, as fMRIprep requires this directory to exist! Doing so will run fMRIprep on the image you want, while ignoring any functional data you might have. 

Then, after your anatomies have been processed and you're happy with them, you can insert your functional data. You can do this by setting the root to the normal path, namely `/home/test/projects/my_project`, in which you have your anatomical and functional runs. But, because you've already ran your anatomical pipeline, fMRIprep will ignore the file in `/home/test/projects/my_project/sub-01/ses-1/anat` and reuse the files created with your custom input.

I use [call_fmriprep](https://github.com/tknapen/tknapen.github.io/blob/master/scripts/wiki/call_fmriprep), a bash script wrapping the call to fMRIprep. This is the usage information:
```bash
---------------------------------------------------------------------------------------------------
call_fmriprep

Wrapper for the fmriprep which is either run locally or submitted to a SGE-cluster by specifying the
last argument as 'SGE' or 'local'. Default is SGE, so if you're on the cluster you can leave it emp-
ty. Do you want to run it locally, make sure you have all dependencies installed and specify the flag
'local'.

There's also a bunch of other things you can customize, but to keep it as simple as possible without
making it similar to the fmriprep call itself, see arguments for customizable options

Arguments:
  -s <sub number>   number of subject's directory from which you can omit "sub-" (e.g., for "sub-001",
                    enter "001")
  -m <mode>         run anatomical workflow only ('anat') or run everything (leave empty). Default is
                    'anat' to get the segmentations right
  -r <root>         project root directory from which to run fmriprep. Default is DIR_DATA_HOME
  -d <derivatives>  derivatives directory. Default is DIR_DATA_DERIV
  -c <SGE|local>    if 'SGE', the script is submitted, while if 'local' is specified, the script is
                    run locally. Takes ages, therefore 'SGE' is default
  -i <simg>         singularity image that can be specified if -c flag is set to SGE
  -b <binding>      binding point that can be specified if -c flag is set to SGE
  -w <work>         working directory to store intermediate files. Default is PATH_HOME/programs/
                    packages/fmriprep
  -l <license>      path to freesurfer license. Make sure license is after the path specified with the
                    -b flag (binding point) if SGE is specified!

Example:
  call_fmriprep -s 001 (simplest form, runs the entire pipeline)
  call_fmriprep -s 001 -m anat (runs anatomical workflows only)

---------------------------------------------------------------------------------------------------
``` 
This makes it relatively easy to switch between anatomical and functional workflows. In that script, the following outputs are used:
```bash
--output-spaces fsnative fsaverage MNI152NLin6Asym:res-1 \
--cifti-outputs 170k \
```
This will give you the data in fsnative (subject's FreeSurfer), fsaverage (average FS), FSL 1mm (MNI152NLin6Asym), and HCP 170k cifti.

I also use a [config](https://github.com/tknapen/tknapen.github.io/blob/master/scripts/wiki/fmriprep_config.json) file, to only use the anatomical scan from the first session. If you don't specify this, and you have multiple sessions with anatomical scans, it will average these images and use that as template. This might mess with your alignment later on. I suspect we won't run into this problem too much, given that we already use each other's anatomies wherever possible. But still, it's good to know.
```json
{
    "t1w": {
        "datatype": "anat",
        "session": "1",
        "suffix": "T1w"
    },
    "bold": {
        "datatype": "func",
        "session": "1",
        "suffix": "bold"
    }
}
```