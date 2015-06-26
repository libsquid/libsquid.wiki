The LibSQUID Python respoitory provides tools that use the
SWIG and Distutils utilities to convert the C source code in the
base [LibSQUID Library](LibSQUID Library) to a Python module.

The basic process to build the Python module is as follows:

1) Clone the base LibSQUID library.  
 **> git clone https://github.com/libsquid/libsquid.git**  
2) Clone the LibSQUID Python library.  
 **> git clone https://github.com/libsquid/libsquid_python.git**  
3) CD into the Python directory and copy over source files  
 **> cd libsquid_python**  
 **> cp ../libsquid/*.c ../libsquid/*.h .**  
4) Edit setup.py to reflect version number in libsquid.h  
5) Run setup.py to build python module  
 **> python setup.py build_ext**  
 Note: Add --inplace arg after build_ext to do local build  
6) If desired on Linux, build and install an rpm  
 **> python setup.py bdist_rpm**  
 **> rpm -Uvh build/pysquid-?.?.?-1.myarch.rpm**  

The Python module provides the following variable definitions:  
DD2R 0.01745329252 // decimal deg to radians  
THETAX 0.7297276562269663 // HSC proj polar dividing line (rad)  
THETAXD 41.810314895778596 // HSC proj polar dividing line (deg)  
KMAX 26 // maximum quad cube resolution  

The following projections are supported:  
0=TSC (tangental), 1=CSC (COBE), 2=QSC (Quadrilateralized), 3=HSC (HEALPix)  

The following functions are provided:  

**sdist=pysquid.sphdist(lon1, lat1, lon2, lat2)**  
Calculate the angular distnace between two points on a sphere.  Angles in radians.  

**(success,newface,newx,newy)=face_range(face, x, y)**  
For x,y coordinates on a given face, computer a new face,x,y if the original
x,y coordinates are outside the range of the original face.

