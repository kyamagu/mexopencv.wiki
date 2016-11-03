# Troubleshooting (UNIX)

## Invalid MEX file or Segmentation fault

If MATLAB says 'Library not loaded' or any other error in the tests, it's
likely a compatibility issue between a system library and MATLAB's internal
library. You might be able to fix this issue by *preloading* the library file.

On Linux, set the correct library path in `LD_PRELOAD` environmental variable.
For example, if you see `GLIBCXX_3.4.15` error in MEX, use the following to
start MATLAB.

    $ LD_PRELOAD=/usr/lib/libstdc++.so.6 matlab

Note that you need to find the correct path to the shared object. For example,
`/usr/lib64/` instead of `/usr/lib/`. You can use `locate` command to find the
location of the shared libraries.

On Mac OS X, this environment variable is named `DYLD_INSERT_LIBRARIES`.

To find what library is conflicting, use `ldd` command both in the Unix shell
and within MATLAB to one of the compiled MEX-files. For example,

``` sh
$ ldd +cv/imread.mexa64    # within UNIX shell
```
``` matlab
>> !ldd +cv/imread.mexa64  % within MATLAB
```

If the output of the `ldd` command gives you different line, that library is
likely to be causing the conflict. Try to preload such a library before
launching MATLAB.

On Mac, you can use `otool -L` command instead of `ldd`.
