The snippet below runs FreeSurfer 6.0's hires recon on an 0.62/4 mm MP2RAGE file, with more-or-less appropriate settings. 

```bash
datadir=/home/raw_data/2017/visual/sequence_testing/7T_MB_TE/2017_05_16/FR/anat/
S=FR_16052017_T1T2
T1=$datadir/mp2rageM.nii.gz
T2=$datadir/mp2rage_INV1.nii.gz

recon-all -all -hires -expert ~/software/freesurfer/submil_expert.txt -i $T1 -T2 $T2 -T2pial -s $S -brainstem-structures -hippocampal-subfields-T1T2 $T2 -label_v1 -openmp 24
```