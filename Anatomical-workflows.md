# Tips and tricks to maximize anatomy data

## Getting rid of noise induced by pymp2rage

![plot](https://github.com/tknapen/tknapen.github.io/blob/master/img/wiki/remove_noise_pymp2rage.png)

Software packages such as FreeSurfer/BET/CAT12 are extremely sensitive to anything that it's not trained to recognize. One of the major problems I've encountered with these software packages is the noise around the brain. This is caused by the combination of the first inversion (INV1) and second inversion (INV2) images that result from the MP2RAGE sequence. One option is to use J. Marques' regularization term, but if you're not extremely concerned with the actual values in the image, but rather the contrast it represents, I have another method for you.

I've drawn inspiration from two sources: Gilles de Hollander's structural preprocessing and Matthan Caan's brain mask from second inversion image. First, we want to create a brain mask. The problem is, all software packages capable of doing this will fail, because of the noise. Luckily, Matthan implemented exactly the thing we need for his MP2RAGE-ME stuff: we create a brain mask from the second inversion image using SPM. For this, we need the following:

* [spmBrainMaskJob.m](https://github.com/tknapen/tknapen.github.io/wiki/Connecting-to-our-server-behind-a-firewall)