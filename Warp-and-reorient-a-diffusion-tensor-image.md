# Important update 2025-05-20

Bugs were identified and fixed in ReorientTensorImage (https://github.com/ANTsX/ANTs/pull/1871). If you had non-identity direction matrices, reorientation from a displacement field was incorrect. If you update to the latest ANTs, you can now use `antsApplyTransforms -e 2` to both resample and reorient, no need to run `ReorientTensorImage`. If you still want / need to use `ReorientTensorImage`, you can now pass an HDF5 composite transform, which may perform better than a single displacement field for large rotations.

Also, you can use the new `ImageMath` command FSLTensorToITK to import tensors from FSL's `dtifit`. If the tensor image has a positive determinant, the x-axis of the tensor will be reversed. This is necessary because ITK expects tensors to be stored in voxel coordinates, while FSL always expects "Radiological" orientation of bvecs and hence tensors, even if the image is not Radiological.


## Input requirements for NIFTI-1 tensor images

Moving image: `dt.nii.gz`
Fixed image: `fixed.nii.gz`

The diffusion tensors must follow the specifications outlined below. See the wiki page for [Importing diffusion tensor data from other software](https://github.com/ANTsX/ANTs/wiki/Importing-diffusion-tensor-data-from-other-software) for examples of how to import tensors from FSL and other software.


## Header requirements

The DT image should be encoded as a symmetric matrix in the NIFTI-1 format. This can be verified by running `PrintHeader` on the image. You should see

```
    dim[0] = 5
```

followed by the x,y,z dimensions of the image, and then

```
    dim[4] = 1
    dim[5] = 6
    dim[6] = 1
    dim[7] = 1
    intent_code = 1005
```

The `intent_code` value of 1005 is the NIFTI-1 code for a symmetric matrix. 


## Component ordering

ITK expects tensors in NIFTI format to follow the NIFTI specification of **lower-triangular** ordering: [dxx, dxy, dyy, dxz, dyz, dzz]. Internally, ITK uses upper-triangular format, so your correct NIFTI tensors will appear upper-triangular in ITK-SNAP.


## Diffusion tensor orientation 

For ANTs to handle the tensor orientation correctly, the tensors must be oriented in the voxel space of the image, such that they can be converted to physical space using the ITK direction matrix. FSL stores tensors in voxel space but only if the voxel space is 'RADIOLOGICAL'. Therefore it may be necessary to flip the x-axis on import. ImageMath does this automatically in the `FSLTensorToITK` command.


# Compute registration

Run `antsRegistration` or `antsRegistrationSyN[Quick].sh`, registering the DT by proxy - for the moving image use B0 (recommended), FA, or some other scalar image(s) in the DT space. This produces the warps `movingDT_ToFixed1Warp.nii.gz` and `movingDT_ToFixed0GenericAffine.mat`, or just `movingDT_ToFixed0GenericAffine.mat` if the transformation does not include deformable registration.


# Apply the transform to the DT image

`antsApplyTransforms` will warp the tensors with the `-e 2` option. As of ANTs 2.6.1, it will also reorient.

```
antsApplyTransforms -d 3 -e 2 -i dt.nii.gz -o dtDeformed.nii.gz \
  -t movingDT_ToFixed1Warp.nii.gz -t movingDT_ToFixed0GenericAffine.mat -r fixed.nii.gz
```

# Interpolation and masking options

The default linear tensor interpolation in ANTs is done in the log space. This is based on a mathematical argument that linear interpolation of the log tensor gives a better result than linear interpolation of the tensor itself, as explained here

https://www.ncbi.nlm.nih.gov/pubmed/16788917

One problem with this approach is how to interpolate background (where the DT is all zeros), since the log of 0 is undefined. By default, `antsApplyTransforms` does not modify these tensors, which are then treated as zero tensors in the log space. This is why DT images with a brain mask often have unrealistic diffusion tensors around the edge of the brain.

To prevent this, specify a background tensor diffusivity with the `-f` option to `antsApplyTransforms`. For example, `-f 0.0007` will replace background (any voxel that is all zeros) with an isotropic DT where each eigenvalue is 0.0007. If your b-values are in the usual units of s / mm^2 , then this ought to create a DT with similar mean diffusivity to those in the brain GM / WM. If your b-values are in different units, scale accordingly. Alternatively, you could use a larger value to simulate interpolation with CSF, which presumably surrounds the brain.

Nearest-neighbor interpolation avoids this issue entirely, though results may be less accurate within the brain.


# Troubleshooting

## Check input tensors

To check the correctness of the tensors in ITK format, use ImageMath and [ITK-SNAP](https://github.com/ANTsX/ANTs/wiki/Using-ITK-SNAP-with-ANTs) for visualization:

```
ImageMath dtFA.nii.gz TensorFA dt.nii.gz
ImageMath dtMD.nii.gz TensorMeanDiffusion dt.nii.gz
ImageMath dtRGB.nii.gz TensorColor dt.nii.gz
itksnap -g dtFA.nii.gz -o dtMD.nii.gz dtRGB.nii.gz
```

If the FA or MD image looks wrong, it is often because the tensors are not stored in the correct component order on disk.

As well as checking the correctness of the scalar values of FA and MD, you should also check that the orientation (particularly left-right) is correct.


## Input tensors are correct; deformed image is misaligned

If the registration is poor or the warps are incorrectly applied, the alignment of the deformed image will be incorrect. Troubleshooting this step can be made easier by using a scalar image in the same space as the diffusion tensors. Check that the registration and call to `antsApplyTransforms` is correct by applying the transforms to the scalar image that were input to the registration (eg, the b=0 volume). [This page](https://github.com/ANTsX/ANTs/wiki/Forward-and-inverse-warps-for-warping-images,-pointsets-and-Jacobians) has more information on ordering and combining warps.


## Deformed image is aligned but the tensor scalars are wrong 

Interpolation artifacts (see above) can cause problems with visualization of the mean diffusivity by introducing outliers around the edge of the brain. Try warping the tensors with `-n NearestNeighbor`.


## Deformed tensor scalars are correct but the reorientation is wrong

Scalar metrics like fractional anisotropy and mean diffusivity are rotationally invariant, meaning they don't change if you apply a rotation to the tensor. So it's possible for FA to be correct but for the tensor orientations to be wrong. This is a difficult issue to solve because it often involves re-exporting the final image to other software that performs tractography.

ANTs uses the ITK direction cosine matrix to transform tensors on disk to physical space. Therefore, reorientation will only work if the b-vectors used to fit the tensor can be rotated to physical space using the image header transform. Example data to test this is available [here](https://github.com/cookpa/antsDTOrientationTests).

Please open an issue if you think you've discovered the tensor reorientation behaving strangely with ANTs >= 2.6.1.