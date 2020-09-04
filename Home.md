# Calculating tSNR
## Image Level

To calculate tSNR within a label (or set of labels) for a 4D image:
```R
img = antsImageRead("mri.nii.gz")
seg = antsImageRead("mri_labels.nii.gz")
tSNR = imageTSNR( img, seg, remove.linear=TRUE)
```
