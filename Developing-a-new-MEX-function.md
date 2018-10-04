# C++ Sources

## Functions

All you need to do is to add your C++ source file in `src/+cv/`. If you want
to add a MEX function called `myfunc`, create `src/+cv/myfunc.cpp`.
The minimum contents of the `myfunc.cpp` would look like this:

``` cpp
#include "mexopencv.hpp"
void mexFunction(int nlhs, mxArray *plhs[], int nrhs, const mxArray *prhs[])
{
    // Check number of arguments
    nargchk(nlhs<=1 && nrhs==1);

    // Convert mxArray to cv::Mat
    cv::Mat mat = MxArray(prhs[0]).toMat();

    // Do whatever you want

    // Convert cv::Mat back to mxArray
    plhs[0] = MxArray(mat);
}
```

This example simply copies an input to a [`cv::Mat`][1] object and then copies
it again to the output. Notice how the [`MxArray`][2] class provided by
mexopencv converts [`mxArray`][3] to [`cv::Mat`][1] object and back. Of course
you would want to do something more with the object. Once you create a new
source file, type `mexopencv.make()` in MATLAB to build your new function. The
compiled MEX function will be located inside `+cv/` and accessible through
`cv.myfunc` within MATLAB.

The [`mexopencv.hpp`][4] header includes the class [`MxArray`][2] to
manipulate [`mxArray`][3] objects. Mostly this class is used to convert
between [OpenCV data types][5] and [`mxArray`][3].

``` cpp
int i              = MxArray(prhs[0]).toInt();
double d           = MxArray(prhs[0]).toDouble();
float f            = MxArray(prhs[0]).toFloat();
bool b             = MxArray(prhs[0]).toBool();
std::string s      = MxArray(prhs[0]).toString();
cv::Mat mat        = MxArray(prhs[0]).toMat();   // For pixels
cv::MatND mat      = MxArray(prhs[0]).toMatND(); // For N-D array
cv::SparseMat sp   = MxArray(prhs[0]).toSparseMat(); // Only double to float
cv::Point pt       = MxArray(prhs[0]).toPoint();
cv::Size sz        = MxArray(prhs[0]).toSize();
cv::Rect rct       = MxArray(prhs[0]).toRect();
cv::Scalar sc      = MxArray(prhs[0]).toScalar();
cv::RotatedRect rr = MxArray(prhs[0]).toRotatedRect();

plhs[0] = MxArray(i);
plhs[0] = MxArray(d);
plhs[0] = MxArray(b);
plhs[0] = MxArray(s);
plhs[0] = MxArray(mat);
plhs[0] = MxArray(sp); // Only 2D float to double
plhs[0] = MxArray(pt);
plhs[0] = MxArray(sz);
plhs[0] = MxArray(rct);
plhs[0] = MxArray(sc);
plhs[0] = MxArray(rr);
```

There are also versions that handle STL vectors of such types.
Check [`MxArray.hpp`][6] for the complete list of the conversion API.
[`mexopencv.hpp`][4] also contains additional helper conversion functions.

## Classes

If you rather want to develop a MATLAB class that internally calls a MEX
function, make use of the `+cv/private/` directory. Any function placed under
private directory is only accessible from `+cv/` directory.

So if you want to design a MATLAB class `cv.MyClass` that wraps the various
behavior of a C++ class, define your MATLAB class at `+cv/MyClass.m` with a
corresponding MEX function in `src/+cv/private/MyClass_.cpp`.
Inside of `+cv/MyClass.m`, you can call `MyClass_()` without the `cv`
namespace. In mexopencv, this is usually used to exposed C++ classes as MATLAB
classes.

Check `+cv/PCA.m` and `src/+cv/private/PCA_.cpp` for a concrete example.


# Unit Tests

You can optionally add a testing script for your new function. The testing
convention in mexopencv is that testing scripts are all written as a static
function in a MATLAB class. For example, `test/unit_tests/TestFilter2D.m` is
a class that describes test cases for `cv.filter2d` function. Inside of the
class, a couple of test cases are written as static functions whose name start
with 'test'.

Testing is performed by `test/UnitTest.m`. It looks for unit testing classes
inside `test/unit_tests/`, invokes all test cases, and reports the results.
Place any resource files necessary for testing inside the `test/` directory.
An example of testing class is shown below:

``` matlab
classdef TestMyFunc
    methods (Static)
        function test_my_func
            src = imread(fullfile(mexopencv.root(),'test','img001.jpg'));
            ref = [1,2,3];                  % reference output
            dst = cv.myfunc(src);           % execute your function
            assert(isequal(dst, ref));      % check the output
        end

        function test_error_argnum
            try
                cv.myfunc('foo');           % myfunc should throw an error
                error('UnitTest:Fail', 'myfunc incorrectly returned');
            catch ME
                assert(strcmp(ME.identifier, 'mexopencv:error'));
            end
        end
    end
end
```

First add the `test` directory to the MATLAB path and invoke [`UnitTest`][7]
to run all the test routines. You can also run `make test` from a Unix shell.


# Documentation

You can create a MATLAB help documentation for a MEX function by having the
same file with '.m' extension. For example, a help file for
`src/+cv/filter2D.cpp` would be `+cv/filter2D.m` placed next to the compiled
MEX function `+cv/filter2D.mex*`. The help file should only contain MATLAB
comments. MATLAB will display the help text when you run `help cv.filter2D`.
An example is shown below:

``` matlab
%MYFUNC  Brief description about my function
%
%     out = cv.myfunc(in)
%
% ## Input
% * __in__ input image.
%
% ## Output
% * __out__ output image.
%
% Detailed description of function continues...
%
% See also: cv.filter2D
%
```

The help file can also contain [Markdown][8] syntax in the comments, which is
processed by [`MDoc`][9] when generating the [HTML documentation][10].


[1]: https://docs.opencv.org/3.4.1/d3/d63/classcv_1_1Mat.html
[2]: http://kyamagu.github.io/mexopencv/html/class_mx_array.html
[3]: https://www.mathworks.com/help/matlab/apiref/mxarray.html
[4]: http://kyamagu.github.io/mexopencv/html/_mx_array_8hpp_source.html
[5]: https://docs.opencv.org/3.4.1/dc/d84/group__core__basic.html
[6]: https://github.com/kyamagu/mexopencv/blob/master/include/MxArray.hpp
[7]: https://github.com/kyamagu/mexopencv/blob/master/test/UnitTest.m
[8]: https://daringfireball.net/projects/markdown/
[9]: https://github.com/kyamagu/mexopencv/blob/master/utils/MDoc.m
[10]: http://kyamagu.github.io/mexopencv/matlab/
