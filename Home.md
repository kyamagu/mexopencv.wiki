# mexopencv Wiki

This page is under construction.

## Compiling OpenCV 3.0 with opencv_contrib in Windows

1. Obtain OpenCV version 3.0. One option is to use these source tarballs (direct download links):
  - https://github.com/Itseez/opencv/archive/3.0.0.zip
  - https://github.com/Itseez/opencv_contrib/archive/3.0.0.zip

2. Extract them to some location. For example, set it so that you end up with these files in the following paths:
  - `C:\OpenCV_3.0.0\opencv\README.md`
  - `C:\OpenCV_3.0.0\opencv_contrib\README.md`

3. Start CMake-gui, and do the following:
  1. set source folder as `C:/OpenCV_3.0.0/opencv`
  2. set destination folder as: `C:/OpenCV_3.0.0/build`
  3. press configure, and choose `Visual Studio 12 2013 Win64`
  4. under "BUILD" group, deselect the following: `BUILD_DOCS`, `BUILD_PACKAGE`, `BUILD_PERF_TESTS`, `BUILD_TESTS`. Also deselect these: `BUILD_opencv_apps`, `BUILD_opencv_cuda*`, `BUILD_opencv_python2`, `BUILD_opencv_ts`.
  5. under "CPACK" group, deselect all
  6. under "OPENCV" group, set `OPENCV_EXTRA_MODULES_PATH` to `C:/OpenCV_3.0.0/opencv_contrib/modules`
  7. under "WITH" group, deselect: `WITH_CUDA`, `WITH_CUFFT`, `WITH_EIGEN`, `WITH_OPENCL*`, `WITH_VTK`
  8. press configure again
  9. under the newly added "BUILD" group (displayed in red), deselect everything except the following modules: `bgsegm`, `latentsvm`, `optflow`, `xfeatures2d`
  10. press configure yet another time
  11. press generate
  12. close CMake

4. Now we compile OpenCV. Open the solution file in Visual Studio: `C:\OpenCV_3.0.0\build\OpenCV.sln`
  1. switch configuration to "Release" mode (or "Debug" if you like)
  2. build solution (this will take a few minutes)
  3. select the "INSTALL" project in the solution explorer, and build it
  4. close Visual Studio

5. The resulting folder is: `C:\OpenCV_3.0.0\build\install` (size about 100MB).
Now we add the `bin` folder (containing the OpenCV DLLs) to the PATH environment variable. In this case the directory to add is:
  - `C:\OpenCV_3.0.0\build\install\x64\vc12\bin`

6. Download mexopencv project. Say you saved it to have this path:
  - `C:\mexopencv\README.markdown`

7. Start MATLAB, and run:

``` matlab
>> cd('C:\mexopencv')
>> addpath('C:\mexopencv')
>> addpath('C:\mexopencv\opencv_contrib')
>> mexopencv.make('opencv_path','C:\OpenCV_3.0.0\build\install', 'opencv_contrib',true)
```
  (It will take several minutes to finish compilation)

8. verify:

```matlab
>> cv.getBuildInformation()
```
