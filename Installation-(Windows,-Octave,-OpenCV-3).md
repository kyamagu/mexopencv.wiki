This page is a guide on how to install mexopencv on Octave for Windows.
It covers [Octave 4][1], [OpenCV 3][2], and latest mexopencv from *master* branch.

# 1) Dependencies

First download all of the following:

- `octave-4.*.zip` from https://ftp.gnu.org/gnu/octave/windows/
- `cmake-*-win32-x86.zip` from https://cmake.org/download/
- `ninja-win.zip` from https://github.com/ninja-build/ninja/releases/latest
- `mingw32-make.exe` from http://www.equation.com/servlet/equation.cmd?fa=make (rename `make.exe` to `mingw32-make.exe`)
- `opencv-3.1.0.zip` from https://github.com/opencv/opencv/archive/3.1.0.zip
- `opencv_contrib-3.1.0.zip` from https://github.com/opencv/opencv_contrib/archive/3.1.0.zip
- `mexopencv-master.zip` from https://github.com/kyamagu/mexopencv/archive/master.zip

Then extract the files to get the following directory structure:

- C:\dev\octave\bin\octave.exe
- C:\dev\cmake\bin\cmake.exe
- C:\dev\ninja\ninja.exe
- C:\dev\make\mingw32-make.exe
- C:\dev\opencv\README.md
- C:\dev\opencv_contrib\README.md
- C:\dev\mexopencv\README.markdown
- C:\dev\build\

Next set up path environment variable to expose all the necessary tools:

``` bat
> set "PATH=C:\dev\ninja;C:\dev\make;C:\dev\cmake\bin;C:\dev\octave\bin;%PATH%"
> set OCTAVE_HOME=C:\dev\octave
```

> **NOTE**: If you're using CMake 3.5 or above, you might need to apply the
> temporary fix below, otherwise switch to CMake 3.4 for now:
>
> ``` sh
> $ cd C:\dev\opencv_contrib
> $ wget https://github.com/opencv/opencv_contrib/pull/627.patch
> $ git apply 627.patch
> ```

# 2) OpenCV

Here we configure and build OpenCV:

``` bat
> cd C:\dev\build
> cmake -G Ninja -DCMAKE_BUILD_TYPE:STRING=Release -DOPENCV_EXTRA_MODULES_PATH:PATH="C:/dev/opencv_contrib/modules" -DWITH_CUDA:BOOL=OFF -DWITH_CUFFT:BOOL=OFF -DWITH_EIGEN:BOOL=OFF -DWITH_MATLAB:BOOL=OFF -DWITH_VTK:BOOL=OFF -DBUILD_DOCS:BOOL=OFF -DBUILD_EXAMPLES:BOOL=OFF -DBUILD_PACKAGE:BOOL=OFF -DBUILD_PERF_TESTS:BOOL=OFF -DBUILD_TESTS:BOOL=OFF -DBUILD_opencv_apps:BOOL=OFF -DBUILD_opencv_contrib_world:BOOL=OFF -DBUILD_opencv_cuda:BOOL=OFF -DBUILD_opencv_cvv:BOOL=OFF -DBUILD_opencv_hdf:BOOL=OFF -DBUILD_opencv_java:BOOL=OFF -DBUILD_opencv_matlab:BOOL=OFF -DBUILD_opencv_python2:BOOL=OFF -DBUILD_opencv_python3:BOOL=OFF -DBUILD_opencv_sfm:BOOL=OFF -DBUILD_opencv_ts:BOOL=OFF -DBUILD_opencv_viz:BOOL=OFF -DBUILD_opencv_world:BOOL=OFF C:\dev\opencv
> cmake --build .
> cmake --build . --target install
> copy /y "c:\dev\build\unix-install\opencv.pc" "c:\dev\build\install"
```

You should now add OpenCV binaries to the system path:

``` bat
> set OPENCV_DIR=C:\dev\build\install
> set "PATH=C:\dev\build\install\x86\mingw\bin;%PATH%"
```

# 3) mexopencv

Finally we build mexopencv in Octave using `mexopencv.make`:

``` octave
>> more off
>> warning('off', 'Octave:shadowed-function')
>> setenv('PATH', ['C:\dev\build\install\x86\mingw\bin' pathsep getenv('PATH')])

>> cd('C:\dev\mexopencv')
>> addpath('C:\dev\mexopencv')
>> addpath('C:\dev\mexopencv\opencv_contrib')
>> addpath('C:\dev\mexopencv\+cv\private')                % due to an Octave bug
>> addpath('C:\dev\mexopencv\opencv_contrib\+cv\private') % due to an Octave bug
>> mexopencv.make('opencv_path','C:\dev\build\install', 'opencv_contrib',true);
```

Alternatively we can also build mexopencv using the `Makefile`:

``` bat
> set PKG_CONFIG_PATH=C:\dev\build\install
> cd C:\dev\mexopencv
> mingw32-make MATLABDIR=/c/dev/octave WITH_OCTAVE=true WITH_CONTRIB=true NO_CV_PKGCONFIG_HACK=true all contrib -j4
```

You can now call OpenCV functions in Octave as:

``` octave
>> cv.getBuildInformation()
```

To verify the installation, you can optionally run the full test suite:

``` octave
>> addpath('C:\dev\mexopencv\test')
>> UnitTest(true);
```

[1]: https://www.gnu.org/software/octave/
[2]: http://opencv.org/
