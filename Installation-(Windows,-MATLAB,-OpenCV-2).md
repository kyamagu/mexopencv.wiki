# Building mexopencv on Windows

## 1) Configure a C/C++ compiler for MEX-files in MATLAB

To build mexopencv MEX-files, you need a standard-compliant C++ compiler
supported by MATLAB. For an up-to-date list of supported compilers for
different versions of MATLAB, see [this page][1].

At the time of writing, Visual Studio 2010 is the recommended version to build
mexopencv on Windows platforms. If you are building for a 64-bit target, you
have two options:
- use Visual Studio Professional edition (make sure "X64 Compilers and Tools"
  component is chosen during installation)
- use Visual C++ Express edition along with latest Windows SDK, both available
  to download for free.

To select a compiler configuration in MATLAB, type the following command, and
follow the instructions (this should be done only once):

``` matlab
>> mex -setup
```

## 2) Install OpenCV library

1. Download the latest pre-built OpenCV 2.4 binaries from
   http://opencv.org/downloads.html
2. Extract/unpack the archive into a destination of your choosing.
   For example `C:\OpenCV`
3. Add the `bin` folder containing the DLL files to the system PATH
   environment variable.
   You should choose the correct binaries depending on your platform
   and compiler. Example `C:\OpenCV\build\x86\vc10\bin`. Be careful that the
   architecture (x86 or x64) should match your MATLAB architecture but not
   your OS. Also VC version (vc10 or vc11) should match the MEX setup (and
   probably MATLAB's internal runtime). For example, if you're running MATLAB
   32-bit in Windows 7 64-bit with Visual Studio 2010 Express, you should use
   x86 and vc10. You might need to reboot for changes to take effect.

Alternatively, you can build OpenCV from the sources. Follow [this tutorial][2]
in the OpenCV documentation for detailed instructions. Just make sure to
organize the output in the same directory layout described before, with a
structure similar to:

    OpenCV
    |
    +- build
        |-- $ARCH (x86, x64)
        |    |-- $COMPILER (vc10, vc11, vc12, ..)
        |          |-- bin
        |          |    |-- opencv_core2411.dll
        |          |    |-- opencv_core2411d.dll
        |          |    +-- ...
        |          +-- lib
        |               |-- opencv_core2411.lib
        |               |-- opencv_core2411d.lib
        |               +-- ...
        +-- include
             |-- opencv
             |    |-- cv.h
             |    +-- ...
             +-- opencv2
                  |-- opencv.hpp
                  +-- ...

## 3) Build mexopencv

Once you satisfy the above requirements, you can proceed to build all MEX
functions. Browse to mexopencv root folder, and type the following in the
MATLAB command window (you need to specify the path where OpenCV library is
installed):

``` matlab
>> mexopencv.make('opencv_path', 'C:\OpenCV\build')
```

Note that if you build OpenCV from source, this path specification might not
work out of the box. Follow the directory layout described above to arrange
the OpenCV .DLL and .LIB files to correctly compile and link your MEX-files
with the library.

To remove existing mexopencv binaries, use the following command.

``` matlab
>> mexopencv.make('clean', true)
```

# Troubleshooting

## Invalid MEX-file or Segmentation fault

Check the following common issues first:

- Make sure the system PATH is set up correctly. This is different from
  `addpath()` in MATLAB. You must have the correct DLL files visible in the
  system path, depending on the MATLAB architecture and the compiler.

- A supported MEX compiler is setup correctly, In Windows 64-bit environment,
  Windows SDK compiler is needed for Visual C++ Express editions. Note that if
  you change the compiler configuration, you should clean any previously
  compiled MEX-files `mexopencv.make('clean',true)` and build again from
  scratch.

If you still see the "Invalid MEX-file" error messages, and you are using
OpenCV DLL's manually built from sources, check that a consistent value
of `_SECURE_SCL` flag was used during compilation. The current version
of `mexopencv.make` script explicitly adds `_SECURE_SCL=1` flag in the
build command for Visual Studio compilers older than 2010,
so that the built MEX-files are compatible with the OpenCV binary
distribution. If you manually built OpenCV with different `_SECURE_SCL` flag,
edit `mexopencv.make` file and change the flag to use a consistent value.

When unspecified, the default value of the [`_SECURE_SCL` flag][3]
depend on the version of the Visual Studio compiler, and whether building is
in "Debug" or "Release" mode:

- VS2010 and newer: In debug mode, the default value for `_SECURE_SCL` is 1.
  In release mode, the default value for `_SECURE_SCL` is 0.
- VS2008 and older: The default value for `_SECURE_SCL` is 1.

Alternatively, you can change the default value for the `_SECURE_SCL` flag in
`mex` command.
To change the default configuration, which is created with the `mex -setup`
command in MATLAB, is located in the following path in recent versions of
Windows.

    %AppData%\MathWorks\MATLAB\(version)\mexopts.bat

Open this file and edit `/D_SECURE_SCL` option. Note that this is usually only
necessary for VS2008 and older.

If you see "Invalid MEX-file" error even when having matched the `_SECURE_SCL`
flag, it probably indicates some other compatibility issues. Please file a bug
report at https://github.com/kyamagu/mexopencv .
Specify your OS and compiler, MATLAB and OpenCV versions, along with any error
messages and/or crash reports.

## Visual Studio 2008 compatibility issue

Some users reported incompatibility with Visual Studio 2008. The current
recommended version to build mexopencv is VS2010. For this reason, mexopencv
on Windows platform does not work with MATLAB R2009b or earlier.

Nevertheless, if you want to try using Visual Studio 2008, obtain `stdint.h`
and use `mexopencv.make` to compile the package. Visual Studio 2008 or earlier
does not comply with C99 standard and lacks `stdint.h` header file. Luckily,
the header file is available on the Web. For example, [here][4].


Place this file under `include` directory in the mexopencv package.

[1]: http://www.mathworks.com/support/sysreq/previous_releases.html
[2]: http://docs.opencv.org/doc/tutorials/introduction/windows_install/windows_install.html#cpptutwindowsmakeown
[3]: http://msdn.microsoft.com/en-us/library/aa985896.aspx
[4]: http://msinttypes.googlecode.com/svn/trunk/stdint.h
