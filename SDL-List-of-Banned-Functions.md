### List of Banned Functions & Safe String Alternatives
The following list of functions in the table includes the recommended replacement from the Safe Strings library, or for cases where an alternate library function is not available/appropriate, directions for using a function from the standard C library is provided. <br/>
The table includes the SDL Banned functions, and adds additional functions common in the Linux environment that, although not on the banned list, operate in a similar way to the banned functions and are therefore similarly susceptible to buffer overflow vulnerabilities. Additionally, some functions, though not banned (e.g. memset()), have a recommended replacement that safely validates parameters.<br/>
The Safe String Library functions provides links to the API Reference page [This is still a work in progress, and not all functions are documented].
<table width="100%" cellspacing="0">
<tbody>
<tr>
<th rowspan="1" colspan="1">​Banned Function</th>
<th rowspan="1" colspan="1">Replacement Function​&nbsp;​&nbsp;​&nbsp;​&nbsp;​&nbsp; </th></tr>
<tr style="text-align: left">
<th rowspan="1" colspan="1" style="font-size: 16px">
<span>​alloca()<br/>_alloca()</span>
</th>
<td>​use malloc() or new() which create memory on the heap, instead of the alloc functions which allocate memory on the stack, as alloc can allow damage to stack frames</td>
</tr>
<tr  style="text-align: left">
<th rowspan="1" colspan="1">
​<b>scanf()<br/>wscanf()<br/>sscanf()<br/>swscanf()<br/>vscanf()<br/>vsscanf()</b></th>
<td>​use fgets() instead of scanf() functions</td>
</tr>
<tr style="text-align: left">
<th rowspan="1" colspan="1">
<b>strlen()<br/>wcslen()</b>
</th>
<td>​<a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-strnlen_s>strnlen_s()</a><br/>
<a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-wcsnlen_s>wcsnlen_s()</a></td>
</tr>
<tr style="text-align: left">
<th rowspan="1" colspan="1">
<b>strtok()<br/> 
strtok_r()<br/>
wcstok()</b></th>
<td><a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-strtok_s>​strtok_s()</a></td>
</tr>
<tr style="text-align: left">
<th rowspan="1" colspan="1">
​<b>strcat()<br/>strncat()<br/>
wcscat()<br/>wcsncat()</b>
</th>
<td><a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-strcat_s>strcat_s()</a>, <a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-strncat_s>​strncat_s()</a>, <strong>strlcat()*</strong><br/><a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-wcscat_s>wcscat_s()</a>, <a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-wcsncat_s>wcsncat_s()</a></td>
</tr>
<tr style="text-align: left">
<th rowspan="1" colspan="1">
​<b>strcpy()<br/>strncpy()<br/>
wcscpy()<br/>wcsncpy()</b>
</th>
<td><a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-strcpy_s>​strcpy_s()</a> <a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-strncpy_s>strncpy_s()</a>, <strong>strlcpy()*</strong><br/>
<a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-wcscpy_s>wc​scpy_s()</a>, <a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-wcsncpy_s>wcsncpy_s()</a><br/></td>
</tr>
<tr style="text-align: left">
<th rowspan="1" colspan="1">
​​<b>memcpy()<br/>wmemcpy()</b>
</th>
<td><a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-memcpy_s>​memcpy_s()</a> <a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-wmemcpy_s>wmemcpy_s()</a></td>
</tr>
<tr><th rowspan="1" colspan="1" style="text-align: left">
​​<b>stpcpy()<br/>
stpncpy()<br/>
wcpcpy()<br/>
wcpncpy()</b>
</th>
<td><a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-stpcpy_s>stpcpy_s()</a>, <a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-stpncpy_s>stpncpy_s()</a><br/><a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-wcpcpy_s>wcpcpy_s()</a>, <a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-wcpcpy_s>wcpncpy_s()</a></td>
</tr>
<tr><th rowspan="1" colspan="1" text-align: left">
<b>memmove()<br/>wmemmove()</b></th>
<td><a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-memmove_s>​memmove_s()</a> <a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-wmemmove_s>wmemmove_s()</a></td>
</tr>
<tr><th rowspan="1" colspan="1" style="text-align: left">
<b>memcmp()<br/>wmemcmp()</b>
</th>
<td rowspan="1">
<a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-memcmp_s>​memcmp_s()</a> <a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-wmemcmp_s>wmemcmp_s()</a></td>
</tr>
<tr><th rowspan="1" colspan="1" text-align: left">
<b>me​mset()<br/>wmemset()</b>
</th>
<td rowspan="1">​<a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-memset_s>memset_s()</a> <a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-wmemset_s>wmemset_s()</a></td>
</tr>
<tr><th rowspan="1" colspan="1" text-align: left">gets()
</th>
<td rowspan="1">​use fgets() instead</td>
</tr>
<tr><th rowspan="1" colspan="1" text-align: left">
<b>
sprintf​()<br/>
vsprintf()<br/>
swprintf()<br/>
vswprintf()</b></th>
<td rowspan="1">​use snprintf() or one of the specialized (non-varg) versions in the safe string library</td>
</tr>
<tr><th rowspan="1" colspan="1" text-align: left">
<b>snprintf()<br/>
vsnprintf()</b>
</th>
<td rowspan="1">​Consider using a wrapper function that avoids the vargs construct and uses compile-time checks on the parameters passed into snprintf(). See example functions in the Safe String library.&#160;&#160;</td>
</tr>
<tr><th rowspan="1" colspan="1" text-align: left">​realpath()
</th>
<td rowspan="1">​continue to use realpath() but use NULL for the second parameter to force allocation of an appropriate sized buffer on the heap.</td>
</tr>
<tr><th rowspan="1" colspan="1" style="text-align: left">
getwd()<br/></th>
<td rowspan="1">​use getcwd() instead because it checks the buffer size</td>
</tr>
<tr><th rowspan="1" colspan="1" text-align: left">
<b>wctomb()<br/>wcrtomb()<br/>wcstombs()<br/>wcsrtombs()<br/>wcsnrtombs()<br/></b>
</th>
<td rowspan="1">​The wide-character to multi-byte string conversion routines can create buffer overflows, but currently no alternatives are provided. If enough requests are made that indicate these functions are in wide use and safer alternatives are needed, these functions may be added to the library extensions.</td></tr></tbody></table>
<br/>
<B>Note *</B>: <B>strlcpy()</B> and <B>strlcat()</B> are not provided in the Safe String Library, but are functions often found in the kernel library, and provide safe string operation, meaning that they do not overrun the buffer size, and they always NULL terminate the result, and the length of the composed string is also returned. These functions are normally considered safer replacements for strcpy() and strcat(). Again, strlcpy() and strlcat() are NOT included in the Safe String Library, but may be found in your version of Linux standard libraries.
