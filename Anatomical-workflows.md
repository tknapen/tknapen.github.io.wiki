# Tips and tricks to maximize anatomy data

Welcome to this page om maximizing the results from your anatomical data! Below I've highlighted a few common problems, and provide alternatives/solutions to optimize your anatomical pipeline. I've also included an image representing my own pipeline, which is embedded in my repository that is still private. Should you be interested in setting this up, please let Tomas Knapen know so we can add you to this repository. For now, I've added example code/scripts that should get you going.

Have fun!

## Conversion software and phase data for NORDIC

One up and coming noise removal strategy is NORDIC. Here, the phase data is used to remove signal components that represent predominantly noise. I'm not too familiar with the specifications, but I do know that it increases tSNR by +25% without affecting pRF-estimates (I'm in the process of quantifying this more in detail). One problem is, however, that `dcm2niix` does not handle this phase data too well every time. It happens that it output segments of your EPI timecourse; chunks of the timeseries. This problem can be solved by reverting to an older version of `dcm2niix`, available on the Spinoza server in `/packages/mricrogl/20190902/Resources/dcm2niix`. This outputs the phase and magnitude images accordingly.

## My pipeline

![plot](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/my_pipeline.png)

I use a whole host of software packages similar to Gilles de Hollander's pipeline described [here](https://www.sciencedirect.com/science/article/pii/S105381192031168X?via%3Dihub). Below I've highlighted some steps. If any of the steps would be of interest to you, don't hesitate to contact me (j.heij@spinozacentre.nl). Beware though, all of this is pretty much still work-in-progress, and we're trying to make it better with every step. 

## Coordinate systems across software packages

![plot](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/headers.png)

A lot of wise words have been written about coordinate systems (see e.g., [nibabel's version](https://nipy.org/nibabel/coordinate_systems.html), or [FreeSurfer's version](https://surfer.nmr.mgh.harvard.edu/fswiki/FsAnat-to-NativeAnat)). This section is mainly concerned with the practicalities and usage across different software packages. Before continuing, please familiarize yourself with the different axes/coordinate representations.

The most important distinction in coordinate systems is whether a system is `neurological` or `radiological`. In the neurological system, the image is as it is: what is depicted on the right represents the right hemisphere and vice versa. The radiological system, however, flips the right/left axis, such that what is depicted on the right represents the left hemisphere, and vice versa. The latter is used most often in neuroimaging software packages. When you type `fslhd <image.nii.gz>` you can see how the axes are represented (see image above). As you can see from the image, all software packages use a different coordinate system, changing the order of your data with every step. This can be tricky if you want to use the output from a particular software package on an image obtained with a different software package. Of course, you can resample everytime, but I feel it's more prone to errors.

So Philips uses AIL, fMRIprep LPI, FreeSurfer RSP, and MNI RPI. You can't really control these software packages, unfortunately. FreeSurfer is always going to use its own coordinate system, and so will fMRIprep. But you can help the crosstalk between these packages. For instance, if you store your image in the LPI (RAS+) convention according to nibabel, fMRIprep will use your image as is (internally, it performs a check whether your image is in the 'correct' convention; doing so already ensures that fMRIprep leaves your input image untouched). So, this synchronizes the affines of fMRIprep output and your input image, meaning you can use masks obtained from fMRIprep on your input image. Now for FreeSurfer, generally this is run by fMRIprep itself. FreeSurfer will store your input image as `rawavg.mgz`. This means that if your image is stored as LPI, so will rawavg.mgz once you convert it back to nii.gz. Though FreeSurfer will still use its isotropic RSP-convention, conversion between FreeSurfer, fMRIprep, and input image will be more straightforward, dropping several interpolation/resample steps. 

The most reliable way to convert your image to LPI (RAS+) is by using the same function that fMRIprep uses internally; `nibabel.as_closest_canonical`, wrapped in this function:

```python
def reorient_img(img, code="RAS", out=None, qform="orig"):
    """
reorient_img

python wrapper for fslswapdim to reorient an input image given an orientation code.
Valid options are: RAS, AIL for now. You can also specify "nb" as code, which re-
orients the input image to nibabel's RAS+ convention.

If no output name is given, it will overwrite the input image.

Args:
    img     : str
            nifti-image to be reoriented

    code    : str
            code for new orientation

    out     : str
            string to output nifti image

    qform   : str|int
            set qform code to original (str 'orig' = default) or a specified in-
            teger

Usage
    reorient_img("input.nii.gz", code="RAS", out="output.nii.gz")
    reorient_img("input.nii.gz", code="AIL", qform=1)
    reorient_img("input.nii.gz", code="AIL", qform='orig')

    """

    import os
    import nibabel as nb
    import numpy as np

    if out != None:
        new = out
    else:
        new = img

    if code.upper() != "NB":

        try:
            os.environ['FSLDIR']
        except:
            raise OSError(
                f'Could not find FSLDIR variable. Are we on a linux system with FSL?')

        pairs = {"L": "LR", "R": "RL", "A": "AP",
                 "P": "PA", "S": "SI", "I": "IS"}
        orient = "{} {} {}".format(
            pairs[code[0].upper()], pairs[code[1].upper()], pairs[code[2].upper()])
        cmd_txt = "fslswapdim {} {} {}".format(img, orient, new)
        os.system(cmd_txt)

    elif code.upper() == "NB":
        # use nibabel's RAS
        img_nb = nb.load(img)
        img_hdr = img_nb.header

        if qform == "orig":
            qform = img_hdr['qform_code']

        ras = nb.as_closest_canonical(img_nb)
        if qform != 0:
            ras.header['qform_code'] = np.array([qform], dtype=np.int16)
        else:
            # set to 1 if original qform code = 0
            ras.header['qform_code'] = np.array([1], dtype=np.int16)

        ras.to_filename(new)
    else:
        raise ValueError(f"Code '{code}' not yet implemented")
```

fMRIprep internally warps your FreeSurfer segmentations to 'native' space (i.e., the input fMRIprep got), which means that if you converted the input image from AIL to LPI, you can now directly use these segmentations on the input image (but check [freesurfer conversions](https://surfer.nmr.mgh.harvard.edu/fswiki/FsAnat-to-NativeAnat) for more details). This could be useful if you're trying to combine segmentations from CAT12, fMRIprep, FreeSurfer, with manual segmentations performed on the input image. It's important here that all affines are the same!

![plot](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/combine_segmentations.png)

The neat this is that Nighres can also deal with the LPI format, so storing your image from the scanner directly to LPI saves you a world of trouble with interpolating/resampling across different spaces.

One final note on Pycortex: when Pycortex imports FreeSurfer anatomies to its database, it introduces a shift in RAS coordinates (see [here](https://gallantlab.github.io/pycortex/_modules/cortex/freesurfer.html)):

```python
# Freesurfer uses FOV/2 for center, let's set the surfaces to use the
# magnet isocenter
trans = nibabel.load(out).get_affine()[:3, -1]
surfmove = trans - np.sign(trans) * [128, 128, 128]

from . import formats
for fsname, name in [(whitematter_surf, "wm"), ('pial', "pia"), ('inflated', "inflated")]:
    for hemi in ("lh", "rh"):
        pts, polys, _ = get_surf(fs_subject, hemi, fsname, freesurfer_subject_dir=freesurfer_subject_dir)
        fname = str(surfs.format(subj=cx_subject, name=name, hemi=hemi))
        formats.write_gii(fname, pts=pts + surfmove, polys=polys)

```

This can be quite confusing when you want to translate coordinates between pycortex, FreeSurfer, and native space. The function below does the opposite of the function above, calculating and returning the offset induced by Pycortex:

```python
def get_ctxsurfmove(subj):

    """
get_ctxsurfmove

Following cortex.freesurfer module: "Freesurfer uses FOV/2 for center, let's set the surfaces to use the magnet isocenter",
where it adds an offset of [128, 128, 128]*the affine of the files in the 'anatomicals'-folder.

This short function fetches the offset added given a subject name, assuming a correct specification of the cortex-directory
as defined by 'database.default_filestore, cx_subject'

Usage:

offset = get_ctxsurfmove("sub-001")

    """

    import cortex
    import nibabel as nb
    import numpy as np
    import os
    opj = os.path.join

    anat = opj(cortex.database.default_filestore, subj, 'anatomicals', 'raw.nii.gz')
    if not os.path.exists(anat):
        raise FileNotFoundError(f'Could not find {anat}')

    trans = nb.load(anat).affine[:3, -1]
    surfmove = trans - np.sign(trans) * [128, 128, 128]

    return surfmove

```

You can then use the snippet below to warp `infile` (in FreeSurfer convention) to the surface of Pycortex (`outfile`) given a `subject` (this should be the name of the subject in the Pycortex-database directory):

```python
# get the surfmove offset from pycortex
offset_t = np.eye(4)
offset_t[:3,-1] = get_ctxsurfmove(subject)

# apply matrix to input affine
in_img = nb.load(infile)
new_aff = offset_t@in_img.affine
nb.Nifti1Image(in_img.get_fdata(), affine=new_aff).to_filename(outfile)
```

Okay, final final note: above you see we dot the transformation matrix with the affine matrix of the input file. This ONLY works this way if the dimensions of the data remain the same. The dot-product method does not correct for voxel sizes or something. So if you're warping points/images from one space to another where the dimensions change, please use `antsApplyTransforms`, `flirt`, or some other warping function that _does_ account for this! 

## Getting rid of noise _around_ your image

![plot](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/remove_noise_pymp2rage.png)

Software packages such as FreeSurfer/BET/CAT12 are extremely sensitive to anything that it's not trained to recognize. One of the major problems I've encountered with these software packages is the noise around the brain. This is caused by the combination of the first inversion (INV1) and second inversion (INV2) images that result from the MP2RAGE sequence. One option is to use J. Marques' regularization term, but if you're not extremely concerned with the actual values in the image, but rather the contrast it represents, I have another method for you.

I've drawn inspiration from two sources: Gilles de Hollander's structural preprocessing and Matthan Caan's brain mask from second inversion image. First, we want to create a brain mask. The problem is, all software packages capable of doing this will fail, because of the noise. Luckily, Matthan implemented exactly the thing we need for his MP2RAGE-ME stuff: we create a brain mask from the second inversion image using SPM. For this, we need the following:

* [spmBrainMaskJob.m](https://github.com/tknapen/tknapen.github.io/blob/master/scripts/wiki/spmBrainMask.m)
* [spmBrainMask_job.m](https://github.com/tknapen/tknapen.github.io/blob/master/scripts/wiki/spmBrainMask_job.m)
* [spmBrainMask_spm12_job.m](https://github.com/tknapen/tknapen.github.io/blob/master/scripts/wiki/spmBrainMask_spm12_job.m)
* [myGRE_BrainMask.m](https://github.com/tknapen/tknapen.github.io/blob/master/scripts/wiki/myGRE_BrainMask.m)
* [call_spmmask](https://github.com/tknapen/tknapen.github.io/blob/master/scripts/wiki/call_spmmask)

Put all the matlab-scripts in some directory and adjust line 94 in `call_spmmask` accordingly. This allows us to make the following call:

`call_spmmask <-s path to spm> <INV2.nii.gz> <mask.nii.gz> <delete temporary files [y|n]>`

With `-s` you can specify where your SPM installation is, the following three arguments are positional arguments consisting of your input image (the second inversion image), the output image (your mask), and a 'y' or 'n' whether you'd like to remove the temporary files (default is yes).

So, let's say my SPM is installed in `/usr/bin/MATLAB/toolbox/spm`, I can do:

`call_spmmask -s /usr/bin/MATLAB/toolbox/spm inv2.nii.gz mask.nii.gz y`

This will give me a nice brain mask as depicted in the 3rd image from the left above. Now that we have a brain mask, we can use a trick from Gilles to mask out the noise in the initial image. For this, we do:

```python
mask = image.math_img('(t1w_mask > 0)', t1w_mask=mask)

new_t1w = image.math_img('t1w * t1w_mask * np.mean(inv2[t1w_mask == 1]/np.max(inv2))'
                            '+ t1w * inv2/np.max(inv2) * (1-t1w_mask)',
                            t1w=t1w_fn,
                            t1w_mask=mask,
                            inv2=inv2)

new_t1w.to_filename(output)
```

This thing is encompassed in [call_rmbackground](https://github.com/tknapen/tknapen.github.io/blob/master/scripts/wiki/call_rmbackground). The call for this script is as follows:

`call_rmbackground -t t1w.nii.gz -m mask.nii.gz -i inv2.nii.gz -o t1w_denoised.nii.gz`

There you have it, my (maybe overcomplicated) way of getting rid of the noise induced by pymp2rage. 

## Getting rid of noise _in_ your image

![Alt Text](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/cat12_mp2rage.gif)

Now that we have removed the noise outside of the brain, we can help our beloved software packages even more by removing noise _inside_ the brain. The idea behind this is that you de-blur the border between gray and white matter. You attempt to sharpen these borders, making the segmentations more crisp. I feel this works pretty good in general, although there is sometimes a tendency of CAT12 to underestimate the gray matter values in the regions most of us are working on/interest in: the occipital area. Keep an eye on this if you use this method. Alright, what do we need for this. 

* CAT12 (ideally version `r1113`, different versions yield different results; contact `j.heij@spinozacentre.nl` for this particular version): to be installed in `spm12/toolbox`. 
* [call_cat12](https://github.com/tknapen/tknapen.github.io/blob/master/scripts/wiki/call_cat12): this script has a similar call to `call_spmmask`, also having an `-s` flag for the SPM-directory (by default, the script will read a `SPM_PATH` variable, so you can also set that and omit the `-s` flag). Additionally, it requires the input image, and the directory to put the output in. A typical call would look like this: 

`call_cat12 -s /path/to/spm t1w.nii.gz /derivatives/cat12/sub-001`.

Voilá, your image should look nicer and ready to go for fMRIprep/FreeSurfer. If you're really hardcore, you can continue to the next section to segment the sagittal sinus with ITK-Snap.

## Getting rid of the sagittal sinus

ToDo..