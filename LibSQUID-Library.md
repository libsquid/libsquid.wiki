The base LibSQUID library provides several functions for working with
[SQUID indexes](SQUID Index), [coordinates](XY Coordinates), and tiles.
The library is written in the C programming language.  The function
prototypes and preprocessor macro definitions are located in the libsquid.h
header file.  The library functions themselves are spread across three C
files; libsquid_base.c, libsquid_projections.c, and libsquid_utils.c.  The
library is currently built using the cmake utility.  It also has a hand
written Make file which should work for most systems.

The libsquid.h header file provides the following macro definititions:  

**LON_DIR -1:**  Define the direction of increasing longitude relative to
increasing x.  Typically this will be set to 1 for geocentric coordinates
and -1 for celestial coordinates.  

**LON_POLE 0:**  Define the longitude (in radians) that corresponds to the
center of [face](Face) 1.  The default setting is 0.  

**KMAX 26:**  This is the maximum resolution parameter permitted by LibSQUID.
26 is the default value and is based on defining the squid index as a 64 bit
integer.  

**enum{TSC, CSC, QSC, HSC}:**  Enumeration of the LibSQUID projection types.
TSC=0, CSC=1, QSC=2, HSC=3.

**enum{NEAREST, BILINEAR, CSPLINE, CCONVOL}:**  Enumeration of the possible
interpolation methods when using LibSQUID to handle images.  These interpolation
types will be described in the section on the interp_img() function.  

**typedef uint64_t ullong:**  Standard type for a squid index, unsigned 64 bit
integer.  

The LibSQUID Library has the following primary functions:  

int **squid_validate**(ullong squid)  
This function is used to test whether a given squid is valid.  The return value
is 1 is the squid is valid and 0 if it is not.  

int **squid_getres**(ullong squid)  
Given a squid, return the [resolution level](Resolution Level).  

int **squid_getface**(ullong squid)  
Given a squid index, return the [face number](Face).  

int **squid2xyfk**(ullong squid, llong *x, llong *y, int *face, int *k)  
Given a squid, return the [quad-tree coordinates](XY Coordinates), face and
resolution level.  Returns 0 on success and -1 on failure.  

int **xyfk2squid**(llong x, llong y, int face, int k, ullong *squid)  
Given quad-tree coordinates (x,y) and the face and resolution level, k, return
the squid index.

int **squid_tside**(int projection, int k, double cdelt, double *tside)  
Given a projection, resolution, and cdelt (deg/pix), return the number of
pixels that would occupy the side of a tile as tside.  Function return is
0 on success and  -1 on failure.

int **squid2sph**(int proj, ullong squid, double *lon, double *lat)  
Given a projection and a squid index, return the longitude and latitude
of the squid center point on the sphere in radians.  Function return is
0 on success and -1 on failure.

int **sph2squid**(int proj, double lon, double lat, int k, ullong *squid)  
Given a latitude and longitude (in radians) and a projection and resolution
level, return the squid index.  Function return is 0 on success and -1 on
failure.

int **squid_corners**(int proj, ullong squid, double *lonarr, double *latarr)  
Given a projection and a squid index return two 4 element arrays which give
the longitude and latitude of the corners o fthe squid tile in radians.
Function return is 0 on success and -1 on failure.

void **sphdist**(double lon1, double lat1, double lon2, double lat2, double *sdist)  
Calculate the spherical distance between two points on the sphere defined
by (lon1,lat1) and (lon2,lat2).  All angles are in radians.

int **quadcube_arrange**(int face, int *fnbr, int *frot)  
Given a face number rueturn two 5 element arrays giving the neighboring faces and
their orientation in the following order [up,down,left,right,back].  The frot
array gives the rotation of the face neighbors; 0=no rotation, 1=90 deg ccw
(x'=-y, y'=x), 2=180 deg ccw (x'=-x, y'=-y), 3=270 deg ccw (x'=y, y'=-x).
Function returns 0 on success and -1 on failure.

int **face_range**(int face, double x, double y, int *newface, double *newx, double *newy)  
Given a face and face coordinates, make sure hte x and y coordinates go from 0 to 1
across the face.  If not, calculate which face the coordinates should really reside in
and return that along with the modified x,y which are now within the 0 to 1 range.
Function returns 0 on success and -1 on failure.

int **xyf2sph**(int proj, double x, double y, int face, double *lon, double *lat)  
Given a projection, face, and face coordinates, return the longitude and latitude in
radians.  Function returns 0 on success and -1 on failure.

int **sph2xyf**(int proj, double lon, double lat, double *x, double *y, int *face)    
Given a projection, lat and lon in radians, return the face and face coordinates.
  Function returns 0 on success and -1 on failure.

int **tile_xy2sph**(int proj, ullong squid, double x, double y, llong tside, double *lon, double *lat)  
Given a projection, squid index, [tile coordinates](XY Coordinates), and tside
return the longitude and latitude in radians.  Function return is 0 on success and -1
on failure.

int **tile_sph2xy**(int proj, ullong squid, double lon, double lat, llong tside, double *x, double *y)  
Given a projection, squid index, longitude and latitude in radians, and tside, return
the tile x,y.  Function return is 0 on success and -1 on failure.

int **[cone_search](Cone Search)**(int proj, double lon, double lat, double srad, int kmin, int kmax,  
long *nfull, ullong **full_tiles, long *npart, ullong **part_tiles)  
Given a projection, longitude, latitude, and search radius, minimum resolution, and
maximum resolution, perform a cone search.  The full_tiles array contains a list of the
squid tiles fully contained within the search radius.  The length of the array is nfull.
The part_tiles array contains a list of the squid tiles that are only partially contained
within the search radius.  The length of that array is npart.  Function return is 0 on
success and -1 on failure.

int **interp_img**(int method, double x, double y, double *img, long naxis1, long naxis2, double *outpix)  
Given an interpolation method (as defined in libsquid.h), floating point x and y value, and an image
array pointer of size x=naxis1, y=naxis2 pixels give the resulting interpolated pixel value.
Function returns 0 on success and -1 on failure.

When built, the LibSQUID library provides the following utility functions in the bin subdirectory.
All of the commands will return a help message if run without arguments.  In general, the angle
values are all in degrees for easier consumption by the user.

**test_libsquid**  
Test the libsquid library for consistency.  The only argument is the projection to be tested.

**squidinfo**  
Given a projection and a squid index, return a bunch of information on it such as the resolution
level, center, and corner coordinates.  Angles are in degrees.

**sph2squid**  
Given a projection, longtiude, latitude, and resolution parameter, return the squid index.
  Angles are in degrees.

**[cone_search](Cone Search)**  
Run the library cone search function and return the results.  Angles in degrees.

**tile_sph2xy**  
Given a squid index denoting a tile, convert latitude and longitude to tile coordinates.
Angles in degrees.

**tile_xy2sph**
Given a squid index denoting a tile, convert tile coordinates to latitude and longitude in
degrees.

