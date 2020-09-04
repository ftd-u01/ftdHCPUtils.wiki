# Calculating tSNR
## Image Level

To calculate tSNR within a label (or set of labels) for a 4D image:
```R
img = antsImageRead("mri.nii.gz")
seg = antsImageRead("mri_labels.nii.gz")
tSNR = imageTSNR( img, seg, remove.linear=TRUE)
```
to restrict the calculation to a subset of possible time-points and labels:
```R
img = antsImageRead("mri.nii.gz")
seg = antsImageRead("mri_labels.nii.gz")
labels = c(1,2,3) # label values as they appear in 'seg'
times = c(1,10,20,30) # time index into 'img'

tSNR = imageTSNR( img, seg, labels=labels, times=times, remove.linear=TRUE)
```
