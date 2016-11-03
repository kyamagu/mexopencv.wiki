# Gotchas and Common Mistakes

## 0-based vs. 1-based indexing

OpenCV uses 0-based indexing while MATLAB uses 1-based indexing. That is,
the top left pixel is `(0,0)` in OpenCV whereas MATLAB treats it as `(1,1)`.
mexopencv does NOT convert image coordinates. Be careful when accessing a
function that deals with [image coordinates][1].

This also applies to functions that deal with indices (meaning that indices in
OpenCV functions are expected to be 0-based).

## Channeled arrays

OpenCV often uses channels as dimensions of coordinate representation, as
seen in [`cv.perspectiveTransform`][2]. In MATLAB, you can make such channeled
array by creating 1xNxd or Nx1xd array for an N-element array of d-dimensional
vectors.

Hint: use [`permute`][3] or [`shiftdim`][4] functions to convert from/to Nxd
numeric array in MATLAB.

## BGR vs. RGB color format

OpenCV often uses a BGR color order, while MATLAB uses RGB order. You can
easily flip color channel in MATLAB using the aptly named function [`flip`][5]:
`bgr = flip(rgb,3)`.

Some mexopencv functions take this into account (e.g [`cv.imread`][6], but it
also has a 'FlipChannels' option to turn this behavior off). The pixel format
issue also applies to most OpenCV drawing functions that take a 'Color'
argument.


[1]: https://www.mathworks.com/help/images/image-coordinate-systems.html
[2]: http://kyamagu.github.io/mexopencv/matlab/perspectiveTransform.html
[3]: https://www.mathworks.com/help/matlab/ref/permute.html
[4]: https://www.mathworks.com/help/matlab/ref/shiftdim.html
[5]: https://www.mathworks.com/help/matlab/ref/flip.html
[6]: http://kyamagu.github.io/mexopencv/matlab/imread.html
