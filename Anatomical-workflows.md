# Tips and tricks to maximize anatomy data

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

```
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