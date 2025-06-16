## Obtaining ITK-SNAP 

[ITK-SNAP](http://itksnap.org) is free software for image segmentation, which is also a very useful platform for viewing input to ANTs and the output of ANTs processing. Documentation and tutorials on the uses of ITK-SNAP are provided on the ITK-SNAP website. Here we show some basic operations for checking image alignment.

ITK-SNAP uses ITK I/O, like ANTs. It is therefore a good tool for previewing how ANTs will interpret a particular image. 


## Previewing image orientation 

Loading the image into ITK-SNAP, you can see how ITK interpreted the physical space of the image. The actual orientation of the image on the screen is a display convention. For example, anatomical right is screen left by default (this can be changed in preferences). What matters is that the labels (L, R, A, P, S, I) agree with the anatomical alignment. If these are correct, then ANTs should have no problems with the image.

If the anatomical labels are not correct, most ANTs processing might still work, as long as all the data is internally consistent. But it's safer to get the orientation correct from the outset. This is particularly important when dealing with data where other geometric information (like gradient directions for diffusion) need to be interpreted correctly.


## Previewing fixed and moving images before registration

Load the fixed image as the main image and the moving image as an overlay in a single window. Verify that the images have the same orientation, and that there is overlap between the foreground of the images. If you can't see the moving image, or only part of it, move on to aligning the centers of mass.

If the orientation is not consistent (for example, the image is flipped left-right or anterior-posterior), this needs to be corrected. ITK-SNAP can do this for you, its command line companion `c3d` can automate the process. ANTs has similar commands like `CopyImageHeaderInformation` and `PermuteFlipImageOrientationAxes`.

If the orientation is consistent (or you can't tell), go to Tools -> Image Registration. A menu will appear on the right. Click "Match by" and select "Centers of Mass". This will apply the same center of mass alignment that `antsRegistration` will do with `-r 1`. If this doesn't help, or makes things worse, you will need to use an alternative initialization.

If you like, you can use ITK-SNAP's built-in manual or automated registration to rigidly or affinely align the images. Once you have the images reasonably overlapping, you can save the transform as a text file by clicking the save icon on the bottom of the registration window. Be sure to save as "ITK Transform Files". You can use this in `antsRegistration` with `-r my_initial_transform.txt`.


## Viewing registration output

After registration, the deformed image produced by `antsRegistration` or `antsApplyTransforms` (with the forward warps) will be resampled into the fixed image space. The deformed and fixed image will therefore always have the same header. They can be loaded into a single SNAP session with one image as the main image. 

## Visualizing warp fields

Warp fields may be loaded as overlays and viewed as vector images (displayed as color-coded vectors, magnitude, or component images) or as a deformation grid. To access these options, right-click the warp field image in the "Cursor Inspector", or navigate to the layer inspector from the Tools menu.


## Physical space coordinates

The cursor position in the toolbox on the left side of the screen is voxel coordinates. Physical space coordinates are shown in the image inspector, available from the Tools menu under "Image Information". 

Point set operations in ANTs require points in ITK LPS+ physical space. Older versions of ITK-SNAP listed these as "World units (ITK)". Newer versions display only NIFTI coordinates, which are RAS+. If you are passing text coordinates to ANTs, they must be LPS+. This means a value of (x,y,z) in NIFTI coordinates would be (-x,-y,z) in the text file. 


## Visualizing diffusion tensors

To compute and visualize diffusion tensor statistics, something like

```
ImageMath dtFA.nii.gz TensorFA dt.nii.gz
ImageMath dtMD.nii.gz TensorMeanDiffusion dt.nii.gz
ImageMath dtRGB.nii.gz TensorColor dt.nii.gz
itksnap -g dtFA.nii.gz -o dtMD.nii.gz dtRGB.nii.gz
```

To display the RGB map as color, go to the Layer Inspector and then click on the RGB overlay, and change display mode to RGB.

An important limitation of this approach is that flips in the coordinate system of the tensors cannot be detected, because the RGB mapping is insensitive to the sign of the vector components. However, you will be able to tell if the tensor components are incorrectly ordered, or if the brain has been flipped.

### Loading the tensor image directly

ITK-SNAP can load the diffusion tensor directly, as a multiple component image. When it does this, it will display the components in **upper-triangular** order, which is what ITK uses internally. This can be confusing because the NIfTI images on disk are required to be in lower-triangular order. So if you are loading a NIfTI tensor into ITK-SNAP, it should display in upper-triangular order.