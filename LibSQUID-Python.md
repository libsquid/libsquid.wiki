The LibSQUID Python respoitory provides tools that use the
SWIG and Distutils utilities to convert the C source code in the
base [LibSQUID Library](LibSQUID Library) to a Python module.

You can download a Linux rpm from the [download](http://libsquid.github.io/downloads/pysquid/)
section and install it.  Or you can download the tar.gz file from the same location, unpack it,
and follow steps 5 and 6 below.

The basic process to build the Python module from scratch is as follows:

1) Clone the base LibSQUID library.  
 **> git clone https://github.com/libsquid/libsquid.git**  
2) Clone the LibSQUID Python library.  
 **> git clone https://github.com/libsquid/libsquid_python.git**  
3) CD into the Python directory and copy over source files  
 **> cd libsquid_python**  
 **> cp ../libsquid/\*.c ../libsquid/\*.h .**  
4) Edit setup.py to reflect version number in libsquid.h  
5) Run setup.py to build python module  
 **> python setup.py build_ext**  
 Note: Add --inplace arg after build_ext to do local build  
6) If desired on Linux, build and install an rpm  
 **> python setup.py bdist_rpm**  
 **> rpm -Uvh build/pysquid-?.?.?-1.myarch.rpm**  

The Python module provides the following variable definitions:  
**DD2R 0.01745329252** // decimal deg to radians  
**THETAX 0.7297276562269663** // HSC proj polar dividing line (rad)  
**THETAXD 41.810314895778596** // HSC proj polar dividing line (deg)  
**KMAX 26** // maximum quad cube resolution  

The following projections are supported:  
**0=TSC (tangental), 1=CSC (COBE), 2=QSC (Quadrilateralized), 3=HSC (HEALPix)**  

The following functions are provided:  

**sdist=sphdist(lon1, lat1, lon2, lat2)**  
Calculate the angular distance between two points on a sphere.  Angles in radians.  

**isvalid=squid_validate(squid)**  
Check if a given squid id value is valid (possible).

**k=squid_getres(squid)**  
Get the resolution level, k, for a given squid id.
See [Resolution Level](Resolution Level).

**face=squid_getface(squid)**  
Get the face number for a given squid id.
See [Face](Face).

**(success,lon,lat)=squid2sph(projection,squid)**  
For a given projection and squid id, return the longitude and
latitude of the squid tile center in radians.

**(success,squid)=sph2squid(projection,lon,lat,k)**  
For a given projection, longitude, latitude (in radians) and resolution
level, return the squid id.

**(success,lon[4],lat[4])=squid_corners(projection,squid)**  
For a given projection and squid id, return the longitude and latitude of
the four corners of the squid tile.

**face=quadcube_getface(lon,lat)**  
For a given longitude and latitude (in radians) return the face number
for the TSC, CSC, and QSC projections.
See [Face](Face).

**face=hsc_getface(lon,lat)**  
For a given longitude and latitude (in radians) return the face number
for the HSC projection.
See [Face](Face).

**(success,lon,lat)=xyf2sph(projection,x,y,face)**  
For a given projection, face, and x,y "face" coordinates return the
longitude and latitude in radians.
See [XY Coordinates](XY Coordinates).

**(success,x,y,face)=sph2xyf(projection,lon,lat)**  
For a given projection, longitude and latitude in radians, return the
face and x,y "face" coordinates.
See [XY Coordinates](XY Coordinates).

**(success,newface,newx,newy)=face_range(face, x, y)**  
For x,y coordinates on a given face, computer a new face,x,y if the original
x,y coordinates are outside the range of the original face.
See [XY Coordinates](XY Coordinates).

**(success,x,y,face,k)=squid2xyfk(squid)**  
For a given squid id, return the "face" x,y coordinates, the face number,
and the resolution level.
See [XY Coordinates](XY Coordinates).

**(success,squid)=xyfk2squid(x,y,face,k)**  
For a given "face" x,y, face value, and resolution, return the squid id.
See [XY Coordinates](XY Coordinates).

**(success, tside)=squid_tside(projection,k,cdelt)**  
For a given projection, resolution (k), and cdelt (deg/pix) return the number of
pixels on the side of a squid tile of resolution k.  Note that the return value
is of type double.  The projection value is ignored, it is only there for backward
compatibility for earlier versions.

**(success,lon,lat)=tile_xy2sph(projection,squid,x,y,nside)**  
For "tile" coordinates x,y on a squid tile (i.e. image) with nside pixels
on a side and given id and projection, return the longitude and latitude in
radians.
See [XY Coordinates](XY Coordinates).

**(success,x,y)=tile_sph2xy(projection,squid,lon,lat,nside)**  
For a given longitude and latitude (in radians) on a squid tile (i.e. image)
with nside pixels on a side and given id and projection return the "tile"
(image) x,y coordinates.
See [XY Coordinates](XY Coordinates).

**(success,lon,lat)=tile_nearest(projection,squid,lons,lats)**  
For any given point on the sphere, lons and lats (in radians), and squid tile
with a given projection and id, return the point on the tile edge closest to
the search point in radians.

**(squidfull[],squidpart[])=cone_search(projection,lon,lat,rad,kmin,kmax)**  
For a given projection, spherical coordianates lon and lat (in radians) and
search radius (in radians) and minimum and maximum resolution levels, return
arrays of the fully contained squid ids and partially contained squid ids.
The fully contained squid ids will be returned at the smallest resolution level
possible whereas all of the partially contained squid ids will be at kmax.
See [Cone Search](Cone Search).

