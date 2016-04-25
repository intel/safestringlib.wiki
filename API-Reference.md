# API Reference Pages

***
### NAME: strnlen_s

<B>SYNOPSIS:</B><br/>
```C
     #include "safe_mem_lib.h"
     rsize_t
     strnlen_s(const char *dest, rsize_t dmax)
``` 
<B>DESCRIPTION:</B> <br/>
    The strnlen_s function computes the length of the string pointed to by dest.<br/>

<B>EXTENSION TO:</B><br/>
    ISO/IEC JTC1 SC22 WG14 N1172, Programming languages, environments and system software <br/>
    interfaces, Extensions to the C Library, Part I: Bounds-checking interfaces<br/>

<B>INPUT PARAMETERS:</B><br/>

    dest      pointer to string

    dmax      restricted maximum length

<B>OUTPUT PARAMETERS:</B><br/>
   none<br/>
 
<B>RUNTIME CONSTRAINTS:</B><br/>
 *    dest shall not be a null pointer
 *    dmax shall not be greater than RSIZE_MAX_STR
 *    dmax shall not equal zero

<B>RETURN VALUE:</B><br/>
 The function returns the string length, excluding  the terminating null character.  If dest is NULL, then strnlen_s returns 0.<br/>
Otherwise, the strnlen_s function returns the number of characters that precede the terminating null character. If there is no null character in the first dmax characters of dest then strnlen_s returns dmax. At most the first dmax characters of dest are accessed by strnlen_s.
 
<B>ALSO SEE:</B><br/>
    strnterminate_s()<br/>

***
### NAME: memcmp_s

<B>SYNOPSIS:</B><br/>
```C
     #include "safe_mem_lib.h"
     errno_t
     memcmp_s(const void *dest, rsize_t dmax,
              const void *src,  rsize_t smax, int *diff)
``` 
<B>DESCRIPTION:</B> <br/>
    Compares memory until they differ, and their difference is returned in diff.<br/>
    If the block of memory is the same, diff=0.<br/>

<B>EXTENSION TO:</B><br/>
    ISO/IEC JTC1 SC22 WG14 N1172, Programming languages, environments and system software <br/>
    interfaces, Extensions to the C Library, Part I: Bounds-checking interfaces<br/>

<B>INPUT PARAMETERS:</B><br/>

    dest      pointer to memory to compare against

    dmax      maximum length of dest, in bytes

    src       pointer to the source memory to compare with dest

    smax      length of the source memory block

    diff      pointer to the diff which is an integer greater than, equal to or less than zero according to
              whether the object pointed to by dest is greater than, equal to or less than the object
              pointed to by src.

<B>OUTPUT PARAMETERS:</B><br/>
   none<br/>
 
<B>RUNTIME CONSTRAINTS:</B><br/>
 *  Neither dest nor src shall be a null pointer.<br/>
 *  Neither dmax nor smax shall be zero.<br/>
 *  dmax shall not be greater than RSIZE_MAX_MEM.<br/>
 *  smax shall not be greater than dmax.<br/>

<B>RETURN VALUE:</B><br/>
 *    EOK        successful operation
 *    ESNULLP    NULL pointer
 *    ESZEROL    zero length
 *    ESLEMAX    length exceeds max limit
 
<B>ALSO SEE:</B><br/>
    memcmp16_s(), memcmp32_s()<br/>

***
###NAME: memcpy_s

<B>SYNOPSIS:</B><br/>
```C
     #include "safe_mem_lib.h"
     errno_t
     memcpy_s(void *dest, rsize_t dmax, const void *src, rsize_t smax)
``` 
<B>DESCRIPTION:</B> <br/>
    This function copies at most smax bytes from src to dest, up to dmax.<br/>

<B>EXTENSION TO:</B><br/>
    ISO/IEC JTC1 SC22 WG14 N1172, Programming languages, environments and system software <br/>
    interfaces, Extensions to the C Library, Part I: Bounds-checking interfaces<br/>

<B>INPUT PARAMETERS:</B><br/>

     dest      pointer to memory that will be replaced by src.
 
     dmax      maximum length of the resulting dest
 
     src       pointer to the memory that will be copied to dest
 
     smax      maximum number bytes of src to copy

<B>OUTPUT PARAMETERS:</B><br/>
   dest is updated<br/>
 
<B>RUNTIME CONSTRAINTS:</B><br/>
 *    Neither dest nor src shall be a null pointer.
 *    Neither dmax nor smax shall be zero.
 *    dmax shall not be greater than RSIZE_MAX_MEM.
 *    smax shall not be greater than dmax.
 *    Copying shall not take place between regions that overlap.
 *    If there is a runtime-constraint violation, the memcpy_s function stores zeros in the ï¬�rst dmax bytes of the region pointed to by dest if dest is not a null pointer and smax is valid.

<B>RETURN VALUE:</B><br/>
 *    EOK        successful operation
 *    ESNULLP    NULL pointer
 *    ESZEROL    zero length
 *    ESLEMAX    length exceeds max limit
 *    ESOVRLP    source memory overlaps destination 

<B>ALSO SEE:</B><br/>
    memcpy16_s(), memcpy32_s(), memmove_s(), memmove16_s(), memmove32_s()<br/>
***
