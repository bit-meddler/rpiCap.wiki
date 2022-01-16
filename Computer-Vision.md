There are two Computer Vision Challenges that need to be solved to make a MoCap Camera.
 - Blob Detection
 - Centroid Fitting

Centroid is a common term in MoCap, meaning the Coordinates of the center of a Marker as seen by a camera, it may also describe the radius of the blob and give it a score for "Circularity".

# Blob Detection
With our 1280x720 8-Bit Image we need to find the bright "blobs" which are the Markers picked out with the camera's strobe light.  Most of the image will be dark - Below a `threshold` value.

## Connected Components Algo
It is possible to find and localize all joined bright pixels in the Image with a single pass.  We will keep a list of "Regions of Interest", and assign RoIs a Unique ID.  It is possible there will be some oddly shaped regions which need to merge with previously detected RoIs, we will also keep a map of _Joiners_ such that after the image has been scanned, any merged RoIs can be joined.
`
1. Skip dark px < threshold, if end of image goto 7
2. when bright px found, determine what the current row of the image is
    2.1 if row is not the last row we examined
    2.2 do housekeeping of the RoI list so only RoIs that can touch this row are available
3. Scan bright line of px till px < threshold, collect statistics
4. Examining the RoI list, does this line touch an RoI?
    4.1 If it touches add to that RoI
    4.2 If it is long and touches another RoI, add this Merge to the joiner map
    4.3 If It didn't touch, insert into the RoI list
5. Keep the last hot line in the 'masterline'
6. goto 1
7. Scan the joiner map, merge any RoIs
7. The RoI List contains all connected regions with px>threshold and their statistics
`

## Hu Moments
The Statistics we collect above are used to compute the _Hu Moments_, the X and Y of the Bright px are multiplied by the px value, so brighter px have a stronger influence.  Some maths is done, and the center of the blob is computed, with a sub pixel level of accuracy. Nice.