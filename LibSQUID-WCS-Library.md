The LibSQUID_WCS library provides additional functionality for interfacing
the base LibSQUID library functions to Mark Calabretta's [WCSLIB](References)
library.  The WCSLIB library is primarily used to add coordinate information
to the headers of astronomical FITS images.  The main purpose of the LibSQUID_WCS
library is to add wcs header information to FITS images that have been projected
onto SQUID tiles.  The primary functions are:  

**int tile_getwcs**(int proj, squid_type squid, squid_type tside, struct wcsprm **wcs)  
This function will return a wcs structure for a SQUID tile image with "tside" pixels
on a side and projection "proj".  The wcs structure can then be applied to functions within the WCSLIB library.
The function returns 0 on success and -1 on failure.  

**int tile_addwcs**(int proj, squid_type squid, struct wcsprm *wcs, char *ihdr, fitsfile *ofptr)  
This function will add WCS information to the header of a squid tile fits image pointed to by *ofptr.
The argument *ihdr is the pointer to the original header string.  The argument *wcs is a
pointer to the wcs structure returned by the tile_getwcs() function.  This function is used
by the [squidfits](squidfits) program to add the WCS information to the headers of the images
it creates.

**int wcs_getsquids**(int proj, struct wcsprm *wcs, double cdelt,long naxes[], int k, squid_type squidarr[], long *nidx)  
This function will return an array of squid ids at resolution level k that are within
a fits image with wcs header struct *wcs.  The "proj" argument is the standard LibSQUID projection.
The "cdelt argument is the degrees/pixel value of the image.  The naxes[] argument is a 2 element
array with the x,y pixel size of the image.  The squidarr[] array output is the list of squid ids within
the image and the nidx value is the number of elements within the squidarr[] array.

Additionally, there are a couple convenience wrapper functions for interfacing to the WCSLIB
library.  

**int wcs_pix2rd**(struct wcsprm *wcs, double x, double y, double *ra, double *dec)  
Given a wcs struct this function will convert x,y to ra,dec (lon,lat) in deg.

**int wcs_rd2pix**(struct wcsprm *wcs, double ra, double dec, double *x, double *y)  
Given a wcs struct, this function will convert ra,dec (lon,lat) in deg to x,y.



