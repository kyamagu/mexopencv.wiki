# Troubleshooting (UNIX)

## Invalid MEX file or Segmentation fault

If MATLAB says 'Library not loaded' or any other error in the tests, it's
likely a compatibility issue between a system library and an internal MATLAB
library. You might be able to fix this issue by *preloading* the library file.

On Linux, set the correct library path in [`LD_PRELOAD`][1] environment
variable. For example, if you see `GLIBCXX_3.4.15` error in MEX, use the
following to start MATLAB.

    $ LD_PRELOAD=/usr/lib/libstdc++.so.6 matlab

Note that you need to find the correct path to the shared object. For example,
`/usr/lib64/` instead of `/usr/lib/`. You can use `locate` command to find the
location of the shared libraries.

On Mac OS X, this environment variable is named [`DYLD_INSERT_LIBRARIES`][2].
For example:

    $ DYLD_INSERT_LIBRARIES=/opt/local/lib/libtiff.3.dylib /Applications/MATLAB_R2012a.app/bin/matlab

To find what library is conflicting, use [`ldd`][3] command both in the Unix
shell and within MATLAB to one of the compiled MEX-files. For example:

``` sh
$ ldd +cv/imread.mexa64    # within UNIX shell
```
``` matlab
>> !ldd +cv/imread.mexa64  % within MATLAB
```

Find any differences in the loaded libraries. Such libraries are likely to be
causing the conflict. Try to preload those libraries before launching MATLAB.

It is probably handy to define a Bash alias to launch MATLAB while preloading
conflicting libraries. Put the following in your `.bashrc` for example:

``` sh
alias matlab='LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libstdc++.so.6:/lib/x86_64-linux-gnu/libgcc_s.so.1 matlab'
```

On Mac, you would use `otool -L` command instead of `ldd`.

Note that if you have the [Computer Vision System Toolbox][4] (CSVT) from
MathWorks, you will likely encounter this type of errors, because that toolbox
internally loads its own version of OpenCV. In that case, use the `LD_PRELOAD`
technique described above to force loading your own OpenCV installation.


## OS X: Compile Error

In Mac OS X, Matlab may require additional setup to use `mex` depending on
the OS version. See [MathWorks support][5] for more information.


## OS X 10.9 and XCode 5

Due to the change in the default C++ runtime in OS X 10.9, you probably need
to tweak a few configurations in `mexopts.sh` to avoid compile issues. If you
haven't run `mex -setup` in MATLAB, please do so first and edit `mexopts.sh`
and change a few variables. Following shows an example:

``` sh
CC='clang'
CXX='clang++'
SDKROOT='/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.9.sdk/'
MACOSX_DEPLOYMENT_TARGET='10.9'
CLIBS="$CLIBS -lc++"
CXXFLAGS="-fno-common -no-cpp-precomp -fexceptions -arch $ARCHS -isysroot $SDKROOT -mmacosx-version-min=$MACOSX_DEPLOYMENT_TARGET -std=c++11 -stdlib=libc++ -DCHAR16_T"
CXXLIBS="$MLIBS -lc++"
```


[1]: http://man7.org/linux/man-pages/man8/ld-linux.so.8.html#ENVIRONMENT
[2]: https://developer.apple.com/legacy/library/documentation/Darwin/Reference/ManPages/man1/dyld.1.html
[3]: http://man7.org/linux/man-pages/man1/ldd.1.html
[4]: https://www.mathworks.com/products/computer-vision/
[5]: http://www.mathworks.com/support/solutions/en/data/1-FR6LXJ/
