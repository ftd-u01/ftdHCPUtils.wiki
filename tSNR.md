# Calculating tSNR
Functions described here:
* calcTSNR() - get tSNR from an array of values
* imageTSNR() - get tSNR from an image and corresponding ROIs
* mapTSNR() - get voxelwise TSNR [WIP]

## Image Level: 
imageTSNR(image, labelImage, times=NULL, labels=NULL, remove.linear=FALSE)

### Parameters
* image - image in which to measure tSNR
* labelImage - image of labeled regions, tSNR will be measured per region
* times - optional array of time indices to used (default = all times)
* labels - optional subset of labels in which to calculate tSNR
* remove.linear - flag to remove linear trends before calculating tSNR
* Returns - data.frame with two columns
  * Label - value of the label in labelImage
  * tSNR - tSNR for the corresponding Label

### Examples
To calculate tSNR within a label (or set of labels) for a 4D image:
```R
img = antsImageRead("mri.nii.gz").                #4D antsImage
seg = antsImageRead("mri_labels.nii.gz").         #3D antsImage
tSNR = imageTSNR(img, seg, remove.linear=TRUE)
```

To restrict the calculation to a subset of possible time-points and labels:
```R
img = antsImageRead("mri.nii.gz")
seg = antsImageRead("mri_labels.nii.gz")
labels = c(1,2,3) # label values as they appear in 'seg'
times = c(1,10,20,30) # time index into 'img'
tSNR = imageTSNR(img, seg, labels=labels, times=times, remove.linear=TRUE)
```

## Data Level:
calcTSNR(signal, times=NULL, remove.linear=FALSE, na.rm=TRUE)

## Parameters
* signal - array of values
* times - optional time values associated with each value in 'signal' [default=c(1:length(signal)]
* remove.linear - flag to remove linear trends from the signal
* na.rm - ignore NA's in the signal
* Returns - tSNR value for the signal

## Examples
If you have already summarized your data (perhaps via QuANTs) then you can use the calcTSNR function, here we are assuming you have a data.frame, 'dat',  with the following columns: 
* Value=ROI mean values
* Time=Time index for ROI mean

You can leave out 'times' if timepoints are all evenly spaced or if remove.linear is set to FALSE
```R 
tSNR = calcTSNR(dat$Value, dat$Times, remove.linear=T)
```

