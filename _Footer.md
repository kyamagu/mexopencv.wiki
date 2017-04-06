**Help:** Stack Overflow ([MATLAB][1], [OpenCV][2]) | [MATLAB Answers][3] | [OpenCV Answers][4]

[1]: http://stackoverflow.com/questions/tagged/matlab
[2]: http://stackoverflow.com/questions/tagged/opencv
[3]: http://www.mathworks.com/matlabcentral/answers/
[4]: http://answers.opencv.org/

 while running mexopencv.make file with contrib I got this error
//Error using mex
   Creating library C:\opencv3.1\mexopencv-3.1.0.1\opencv_contrib\+cv\private\BriefDescriptorExtractor_.lib and object
   C:\opencv3.1\mexopencv-3.1.0.1\opencv_contrib\+cv\private\BriefDescriptorExtractor_.exp
BriefDescriptorExtractor_.obj : error LNK2019: unresolved external symbol "struct cv::Ptr<class
cv::xfeatures2d::BriefDescriptorExtractor> __cdecl createBriefDescriptorExtractor(class std::_Vector_const_iterator<class
std::_Vector_val<struct std::_Simple_types<class MxArray> > >,class std::_Vector_const_iterator<class
std::_Vector_val<struct std::_Simple_types<class MxArray> > >)"
(?createBriefDescriptorExtractor@@YA?AU?$Ptr@VBriefDescriptorExtractor@xfeatures2d@cv@@@cv@@V?$_Vector_const_iterator@V?$_Vector_val@U?$_Simple_types@VMxArray@@@std@@@std@@@std@@0@Z)
referenced in function mexFunction
C:\opencv3.1\mexopencv-3.1.0.1\opencv_contrib\+cv\private\BriefDescriptorExtractor_.mexw64 : fatal error LNK1120: 1
unresolved externals



Error in mexopencv.make (line 139)
            if ~opts.dryrun, eval(cmd); end
