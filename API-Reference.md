# API Reference Pages

***
### NAME: strcpy_s

<B>SYNOPSIS:</B><br/>
```C
     #include "safe_mem_lib.h"
     errno_t
     strcpy_s(char *dest, rsize_t dmax, const char *src)
``` 
<B>DESCRIPTION:</B> <br/>
The strcpy_s function copies the string pointed to by src (including the terminating null character) into the array pointed to by dest. All elements following the terminating null character (if any) written by strcpy_s in the array of dmax characters pointed to by dest are nulled when strcpy_s returns.<br/>

<B>EXTENSION TO:</B><br/>
    ISO/IEC JTC1 SC22 WG14 N1172, Programming languages, environments and system software <br/>
    interfaces, Extensions to the C Library, Part I: Bounds-checking interfaces<br/>

<B>INPUT PARAMETERS:</B><br/>

      dest      pointer to string that will be replaced by src.
 
      dmax      restricted maximum length of dest
 
      src       pointer to the string that will be copied to dest

<B>OUTPUT PARAMETERS:</B><br/>
   dest      updated<br/>
 
<B>RUNTIME CONSTRAINTS:</B><br/>
 *    Neither dest nor src shall be a null pointer.
 *    dmax shall not be greater than RSIZE_MAX_STR.
 *    dmax shall not equal zero.
 *    dmax shall be greater than strnlen_s(src, dmax).
 *    Copying shall not take place between objects that overlap.
 *    If there is a runtime-constraint violation, then if dest is not a null pointer and destmax is greater than zero and not greater than RSIZE_MAX_STR, then strcpy_s nulls dest.

<B>RETURN VALUE:</B><br/>
 *    EOK        successful operation, the characters in src were copied into dest and the result is null terminated.
 *    ESNULLP    NULL pointer
 *    ESZEROL    zero length
 *    ESLEMAX    length exceeds max limit
 *    ESOVRLP    strings overlap
 *    ESNOSPC    not enough space to copy src 

<B>ALSO SEE:</B><br/>
    strcat_s(), strncat_s(), strncpy_s()<br/>

***
### NAME: strncat_s

<B>SYNOPSIS:</B><br/>
```C
     #include "safe_mem_lib.h"
     errno_t
     strncat_s(char *dest, rsize_t dmax, const char *src, rsize_t slen)
``` 
<B>DESCRIPTION:</B> <br/>
The strncat_s function appends a copy of the string pointed to by src (including the terminating null character) to the end of the string pointed to by dest. The initial character from src overwrites the null character at the end of dest.<br/>
All elements following the terminating null character (if any) written by strncat_s in the array of dmax characters pointed to by dest take unspecified values when strncat_s returns.<br/>

<B>EXTENSION TO:</B><br/>
    ISO/IEC JTC1 SC22 WG14 N1172, Programming languages, environments and system software <br/>
    interfaces, Extensions to the C Library, Part I: Bounds-checking interfaces<br/>

<B>INPUT PARAMETERS:</B><br/>

    dest      pointer to string that will be extended by src
              if dmax allows. The string is null terminated.
              If the resulting concatenated string is less
              than dmax, the remaining slack space is nulled.
 
     dmax      restricted maximum length of the resulting dest,
               including the null
 
     src       pointer to the string that will be concatenaed
               to string dest
 
     slen      maximum characters to append

<B>OUTPUT PARAMETERS:</B><br/>
   dest      updated string<br/>
 
<B>RUNTIME CONSTRAINTS:</B><br/>
 *    Neither dest nor src shall be a null pointer
 *    dmax shall not equal zero
 *    dmax shall not be greater than RSIZE_STR_MAX
 *    dmax shall be greater than strnlen_s(src,m).
 *    Copying shall not takeplace between objects that overlap
 *    If there is a runtime-constraint violation, then if dest is not a null pointer and dmax is greater than zero and not greater thanRSIZE_MAX, then strncat_s sets dest[0] to the null character.

<B>RETURN VALUE:</B><br/>
 *     EOK        successful operation, all the characters from src were appended to dest and the result in dest is null terminated.
 *     ESNULLP    NULL pointer
 *     ESZEROL    zero length
 *     ESLEMAX    length exceeds max limit
 *     ESUNTERM   dest not terminated
 
<B>ALSO SEE:</B><br/>
    <br/>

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
###NAME: wcsnlen_s

<B>SYNOPSIS:</B><br/>
```C
     #include "safe_str_lib.h"
     rsize_t
     wcsnlen_s(const wchar_t *dest, rsize_t dmax)
``` 
<B>DESCRIPTION:</B> <br/>
    The wcsnlen_s function computes the length of the wide character string pointed to by dest.<br/>

<B>EXTENSION TO:</B><br/>
    ISO/IEC JTC1 SC22 WG14 N1172, Programming languages, environments and system software <br/>
    interfaces, Extensions to the C Library, Part I: Bounds-checking interfaces<br/>

<B>INPUT PARAMETERS:</B><br/>

    dest      pointer to wide character string

    dmax      restricted maximum length

<B>OUTPUT PARAMETERS:</B><br/>
   none<br/>
 
<B>RUNTIME CONSTRAINTS:</B><br/>
 *    dest shall not be a null pointer
 *    dmax shall not be greater than RSIZE_MAX_STR
 *    dmax shall not equal zero

<B>RETURN VALUE:</B><br/>
The function returns the number of wide characters in the string pointed to by dest, excluding  the terminating null character. If dest is NULL, then wcsnlen_s returns 0.<br/>
Otherwise, the wcsnlen_s function returns the number of wide characters that precede the terminating null character. If there is no null character in the first dmax characters of dest then wcsnlen_s returns dmax. At most the first dmax characters of dest are accessed by wcsnlen_s.
 
<B>ALSO SEE:</B><br/>
    strnlen_s, strnterminate_s()<br/>

***
### NAME: wcscpy_s

<B>SYNOPSIS:</B><br/>
```C
     #include "safe_str_lib.h"
     errno_t
     wcscpy_s(wchar_t* dest, rsize_t dmax, const wchar_t* src)
``` 
<B>DESCRIPTION:</B> <br/>
The wcscpy_s function copies the wide character string pointed to by src (including the terminating null character) into the array pointed to by dest. All elements following the terminating null character (if any) written by strcpy_s in the array of dmax characters pointed to by dest are nulled when wcscpy_s returns.

<B>EXTENSION TO:</B><br/>
    ISO/IEC JTC1 SC22 WG14 N1172, Programming languages, environments and system software <br/>
    interfaces, Extensions to the C Library, Part I: Bounds-checking interfaces<br/>

<B>INPUT PARAMETERS:</B><br/>

      dest      pointer to string that will be replaced by src.
 
      dmax      restricted maximum length of dest
 
      src       pointer to the wide character string that will be copied to dest

<B>OUTPUT PARAMETERS:</B><br/>
   dest      updated<br/>
 
<B>RUNTIME CONSTRAINTS:</B><br/>
 *    Neither dest nor src shall be a null pointer.
 *    dmax shall not be greater than RSIZE_MAX_STR.
 *    dmax shall not equal zero.
 *    dmax shall be greater than wcsnlen_s(src, dmax).
 *    Copying shall not take place between objects that overlap.
 *    If there is a runtime-constraint violation, then if dest is not a null pointer and destmax is greater than zero and not greater than RSIZE_MAX_STR, then wcscpy_s nulls dest.

<B>RETURN VALUE:</B><br/>
 *    EOK        successful operation, the characters in src were copied into dest and the result is null terminated.
 *    ESNULLP    NULL pointer
 *    ESZEROL    zero length
 *    ESLEMAX    length exceeds max limit
 *    ESOVRLP    strings overlap
 *    ESNOSPC    not enough space to copy src 

<B>ALSO SEE:</B><br/>
    strcpy_s, strcat_s(), strncat_s(), strncpy_s(), wcscat_s()
***

