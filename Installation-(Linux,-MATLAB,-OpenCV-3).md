This page provides a guide on how to install mexopencv with MATLAB on Ubuntu.
It covers OpenCV 3 and latest mexopencv.

We compile OpenCV with "contrib" modules, which provide non-free features
such as SIFT and SURF, as well as other experimental algorithms not included
in main distribution.


## 1) OpenCV

Refer to the same instructions from [here][1] for compiling OpenCV (step 2).
You can also consult OpenCV's [installation tutorial][2] for building from
source (as long as you use the 3.3.0 version, and not `master`).


## 2) mexopencv

Download the latest version of mexopencv:

``` sh
$ cd ~/cv
$ wget -O mexopencv-master.zip https://github.com/kyamagu/mexopencv/archive/master.zip
$ unzip mexopencv-master.zip && mv mexopencv-master mexopencv
```

Compile the MEX-files:

``` sh
$ cd ~/cv/mexopencv
$ make MATLABDIR=/usr/local/matlab/R2017a WITH_CONTRIB=true NO_CV_PKGCONFIG_HACK=true all contrib
```

Once it's done, you can start using OpenCV functions in MATLAB:

``` matlab
>> cd('~/cv/mexopencv')
>> addpath('~/cv/mexopencv')
>> addpath('~/cv/mexopencv/opencv_contrib')
>> cv.getBuildInformation()
```

You might wanna use `savepath()` if you don't want to have to repeat the
`addpath()` calls every time MATLAB is started.

You can optionally run the full test suite as:

``` matlab
>> addpath('~/cv/mexopencv/test')
>> UnitTest('ContribModules',true)
```


[1]: https://github.com/kyamagu/mexopencv/wiki/Installation-%28Linux%2C-Octave%2C-OpenCV-3%29#2-opencv
[2]: https://docs.opencv.org/3.3.0/d7/d9f/tutorial_linux_install.html
