### List of Banned Functions & Safe String Alternatives
The following list of functions in the table includes the recommended replacement from the Safe Strings library, or for cases where an alternate library function is not available/appropriate, directions for using a function from the standard C library is provided. Banned functions in orange are new additions to the banned C list; functions in blue are not banned, but recommended to be replaced with safer alternatives.
<table width="100%" cellspacing="0">
<tbody>
<tr>
<th rowspan="1" colspan="1">​Banned Function</th>
<th rowspan="1" colspan="1">Replacement Function​</th></tr>
<tr style="text-align: left">
<th rowspan="1" colspan="1" style="font-size: 16px">
<span>​alloca()<br/>_alloca()</span>
</th>
<td>​use malloc() or new() which create memory on the heap, instead of the alloc functions which allocate memory on the stack, as alloc can allow damage to stack frames</td>
</tr>
<tr  style="text-align: left">
<th rowspan="1" colspan="1">
​<b>scanf()<br/>wscanf()<br/>sscanf()<br/>swscanf()<br/>vscanf()<br/>vsscanf()</b></th>
<td>​use fgets() instand of scanf() functions</td>
</tr>
<tr style="text-align: left">
<th rowspan="1" colspan="1">
<b>strlen()<br/>wcslen()</b>
</th>
<td>​<a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-strnlen_s>strnlen_s()</a><br/>
wcsnlen_s()</td>
</tr>
<tr style="text-align: left">
<th rowspan="1" colspan="1">
<b>strtok() 
strtok_r()
wcstok()
</b></th>
<td>​strtok_s()</td>
</tr>
<tr style="text-align: left">
<th rowspan="1" colspan="1">
​<b>strcat()<br/>strncat()<br/>
wcscat()<br/>wcsncat()</b>
</th>
<td>strcat_s(), <a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-strncat_s>​strncat_s()</a>, <strong>strlcat()</strong><br/>wcscat_s(), wcsncat_s()</td>
</tr>
<tr style="text-align: left">
<th rowspan="1" colspan="1">
​<b>strcpy() strncpy()<br/>
wcscpy() wcsncpy()</b></th>
<td><a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-strcpy_s>​strcpy_s()</a> strncpy_s(), <strong>strlcpy()</strong><br/>
wc​scpy_s() wcsncpy_s()<br/></td>
</tr>
<tr class="ms-rteTableOddRow-default" style="text-align: left"><th class="ms-rteTableFirstCol-default" rowspan="1" colspan="1">​​<b class="ms-rteFontFace-5" style="font-size: 16px">memcpy() <span class="ms-rteForeColor-3" style="text-decoration: none">wmemcpy()</span></b></th>
<td><a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-memcpy_s>​memcpy_s()</a> wmemcpy_s()</td>
</tr>
<tr><th rowspan="1" colspan="1" style="text-align: left">
​​<b>stpcpy()<br/>
stpncpy()<br/>
wcpcpy()<br/>
wcpncpy()</b>
</th>
<td class="ms-rteTableOddCol-default">​stpcpy_s() stpncpy_s()<br/>wcpcpy_s() wcpncpy_s()</td></tr>
<tr class="ms-rteTableOddRow-default"><th class="ms-rteForeColor-3 ms-rteTableFirstCol-default" rowspan="1" colspan="1" style="text-decoration: none; text-align: left"><span style="text-decoration: none">​</span><b class="ms-rteFontFace-5 ms-rteForeColor-3" style="font-size: 16px; text-decoration: none">memmove() wmemmove()</b></th>
<td class="ms-rteTableOddCol-default">​memmove_s() wmemmove_s()</td></tr>
<tr class="ms-rteTableEvenRow-default"><th class="ms-rteTableFirstCol-default" rowspan="1" colspan="1" style="text-align: left"><b class="ms-rteFontFace-5 ms-rteThemeForeColor-5-3" style="font-size: 16px; text-decoration: none">memcmp() wmemcmp()</b><br/></th>
<td rowspan="1">
<a href=https://github.com/01org/safestringlib/wiki/API-Reference#name-memcmp_s>​memcmp_s()</a> wmemcmp_s()</td>
</tr>
<tr class="ms-rteTableOddRow-default"><th class="ms-rteThemeForeColor-5-3 ms-rteTableFirstCol-default" rowspan="1" colspan="1" style="text-decoration: none; text-align: left"><b class="ms-rteFontFace-5 ms-rteThemeForeColor-5-3" style="font-size: 16px; text-decoration: none; text-align: left">me​mset() wmemset()</b><span style="text-decoration: none">​</span></th>
<td class="ms-rteTableOddCol-default" rowspan="1">​memset_s() wmemset_s()</td></tr>
<tr class="ms-rteTableEvenRow-default"><th class="ms-rteFontFace-5 ms-rteTableFirstCol-default" rowspan="1" colspan="1" style="font-size: 16px; text-align: left">​<span>gets()</span></th>
<td rowspan="1">​use fgets() instead</td>
</tr>
<tr><th rowspan="1" colspan="1" text-align: left">
<b>
sprintf​()<br/>
vsprintf()<br/>
swprintf()<br/>
vswprintf()</b></th>
<td class="ms-rteTableOddCol-default" rowspan="1">​use snprintf() or one of the specialized (non-varg) versions in the safe string library</td>
</tr>
<tr><th rowspan="1" colspan="1" text-align: left">
<b>snprintf()<br/>
vsnprintf()</b>
</th>
<td rowspan="1">​Consider using a wrapper function that avoids the vargs construct and uses compile-time checks on the parameters passed into snprintf(). See example functions in the SeCoE&#160;Safe String library.&#160;&#160;</td>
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
<b>wctomb()<br/>wcrtomb()<br/>wcstombs()<br/>wcsrtombs()<br/>wcsnrtombs()</b>
</th>
<td rowspan="1">​The wide-character to multi-byte string conversion routines can create buffer overflows, but currently no alternatives are provided. If it is determined that alternatives are needed for Intel code, these will be added to the SeCoE library extensions.&#160;</td></tr></tbody></table>
