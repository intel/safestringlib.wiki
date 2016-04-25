### List of Banned Functions & Safe String Alternatives
The following list of functions in the table includes the recommended replacement from the Safe Strings library, or for cases where an alternate library function is not available/appropriate, directions for using a function from the standard C library is provided. Banned functions in orange are new additions to the banned C list; functions in blue are not banned, but recommended to be replaced with safer alternatives.
<table width="100%" cellspacing="0">
<tbody>
<tr>
<th rowspan="1" colspan="1">​Banned Function</th>
<th rowspan="1" colspan="1">Replacement Function​</th></tr>
<tr style="text-align: left">
<th rowspan="1" colspan="1" style="font-size: 16px">
<span>​alloca()&#160;_alloca()</span>
</th>
<td>​use malloc() or new() which create memory on the heap, instead of the alloc functions which allocate memory on the stack, as alloc can allow damage to stack frames</td>
</tr>
<tr  style="text-align: left">
<th rowspan="1" colspan="1">
​<b><span style="font-size: 12pt; font-family: calibri, sans-serif; line-height: 115%">scanf()</span></b>
<span style="font-size: 12pt; font-family: calibri, sans-serif; line-height: 115%">&#160;<b>wscanf()</b>&#160;<b>sscanf()</b>&#160;<br/><b>swscanf()&#160;</b></span><b class="ms-rteForeColor-3" style="text-decoration: none"><span style="font-size: 12pt; font-family: calibri, sans-serif; line-height: 115%">vscanf()&#160;vsscanf()&#160;</span></b></th>
<td>​use fgets() instand of scanf() functions</td></tr>
<tr style="text-align: left"><th rowspan="1" colspan="1<b class="ms-rteFontFace-5" style="font-size: 16px"><span>strlen() <span class="ms-rteForeColor-3" style="text-decoration: none">wcslen()</span></span></b>
</th>
<td>​strnlen_s() &#160;wcsnlen_s()</td></tr>
<tr class="ms-rteTableEvenRow-default" style="text-align: left"><th class="ms-rteTableFirstCol-default" rowspan="1" colspan="1">​<span class="ms-rteFontFace-5" style="font-size: 16px">​</span><b class="ms-rteFontFace-5" style="font-size: 16px">strtok() <span class="ms-rteForeColor-3" style="text-decoration: none">strtok_r()<span style="text-decoration: none"> </span></span><span class="ms-rteForeColor-3" style="text-decoration: none">wcstok()</span></b></th>
<td class="ms-rteTableOddCol-default">​strtok_s()</td></tr>
<tr class="ms-rteTableOddRow-default" style="text-align: left"><th class="ms-rteTableFirstCol-default" rowspan="1" colspan="1">​<b class="ms-rteFontFace-5" style="font-size: 16px">strcat() strncat() <br/><span class="ms-rteForeColor-3" style="text-decoration: none">wcscat() wcsncat()</span></b></th>
<td class="ms-rteTableOddCol-default">strcat_s()&#160;​strncat_s(), <strong>strlcat()</strong><br/>wcscat_s()&#160;wcsncat_s()</td></tr>
<tr class="ms-rteTableEvenRow-default" style="text-align: left"><th class="ms-rteTableFirstCol-default" rowspan="1" colspan="1">​<b class="ms-rteFontFace-5" style="font-size: 16px">strcpy() strncpy()<br/><span class="ms-rteForeColor-3" style="text-decoration: none">wcscpy() wcsncpy()</span></b></th>
<td class="ms-rteTableOddCol-default">​strcpy_s() strncpy_s(), <strong>strlcpy()</strong><br/>wc​scpy_s() wcsncpy_s()<br/></td></tr>
<tr class="ms-rteTableOddRow-default" style="text-align: left"><th class="ms-rteTableFirstCol-default" rowspan="1" colspan="1">​​<b class="ms-rteFontFace-5" style="font-size: 16px">memcpy() <span class="ms-rteForeColor-3" style="text-decoration: none">wmemcpy()</span></b></th>
<td class="ms-rteTableOddCol-default">​memcpy_s() wmemcpy_s()</td></tr>
<tr class="ms-rteTableEvenRow-default"><th class="ms-rteTableFirstCol-default" rowspan="1" colspan="1" style="text-align: left">​​<b class="ms-rteFontFace-5 ms-rteForeColor-3" style="font-size: 16px; text-decoration: none">stpcpy() stpncpy()<br/>wcpcpy() wcpncpy()</b></th>
<td class="ms-rteTableOddCol-default">​stpcpy_s() stpncpy_s()<br/>wcpcpy_s() wcpncpy_s()</td></tr>
<tr class="ms-rteTableOddRow-default"><th class="ms-rteForeColor-3 ms-rteTableFirstCol-default" rowspan="1" colspan="1" style="text-decoration: none; text-align: left"><span style="text-decoration: none">​</span><b class="ms-rteFontFace-5 ms-rteForeColor-3" style="font-size: 16px; text-decoration: none">memmove() wmemmove()</b></th>
<td class="ms-rteTableOddCol-default">​memmove_s() wmemmove_s()</td></tr>
<tr class="ms-rteTableEvenRow-default"><th class="ms-rteTableFirstCol-default" rowspan="1" colspan="1" style="text-align: left"><b class="ms-rteFontFace-5 ms-rteThemeForeColor-5-3" style="font-size: 16px; text-decoration: none">memcmp() wmemcmp()</b><br/></th>
<td class="ms-rteTableOddCol-default" rowspan="1">​memcmp_s() wmemcmp_s()</td></tr>
<tr class="ms-rteTableOddRow-default"><th class="ms-rteThemeForeColor-5-3 ms-rteTableFirstCol-default" rowspan="1" colspan="1" style="text-decoration: none; text-align: left"><b class="ms-rteFontFace-5 ms-rteThemeForeColor-5-3" style="font-size: 16px; text-decoration: none; text-align: left">me​mset() wmemset()</b><span style="text-decoration: none">​</span></th>
<td class="ms-rteTableOddCol-default" rowspan="1">​memset_s() wmemset_s()</td></tr>
<tr class="ms-rteTableEvenRow-default"><th class="ms-rteFontFace-5 ms-rteTableFirstCol-default" rowspan="1" colspan="1" style="font-size: 16px; text-align: left">​<span>gets()</span></th>
<td class="ms-rteTableOddCol-default" rowspan="1">​use fgets() instead</td></tr>
<tr class="ms-rteTableOddRow-default"><th class="ms-rteThemeForeColor-2-2 ms-rteTableFirstCol-default" rowspan="1" colspan="1" style="text-decoration: none; text-align: left"><b style="text-decoration: none"><span style="font-size: 12pt; font-family: calibri, sans-serif; line-height: 115%">sprintf​()</span></b><span style="font-size: 12pt; text-decoration: none; font-family: calibri, sans-serif; line-height: 115%">&#160;</span><b style="text-decoration: none"><span style="font-size: 12pt; font-family: calibri, sans-serif; line-height: 115%">vsprintf()&#160;<br/></span></b><span style="font-size: 12pt; text-decoration: none; font-family: calibri, sans-serif; line-height: 18.39px"><b>swprintf()</b></span><b style="text-decoration: none"><span style="font-size: 12pt; font-family: calibri, sans-serif; line-height: 18.39px">&#160;</span></b><b style="text-decoration: none"><span style="font-size: 12pt; font-family: calibri, sans-serif; line-height: 115%">vswprintf()</span></b><span style="text-decoration: none">​</span></th>
<td class="ms-rteTableOddCol-default" rowspan="1">​use snprintf() or one of the specialized (non-varg) versions in the safe string library</td></tr>
<tr class="ms-rteTableEvenRow-default"><th class="ms-rteThemeForeColor-2-2 ms-rteTableFirstCol-default" rowspan="1" colspan="1" style="text-decoration: none; text-align: left"><span class="ms-rteThemeForeColor-5-3" style="text-decoration: none">​</span><b class="ms-rteThemeForeColor-5-3" style="text-decoration: none"><span style="font-size: 12pt; font-family: calibri, sans-serif; line-height: 18.39px">snprintf()</span></b><span class="ms-rteThemeForeColor-5-3" style="font-size: 12pt; text-decoration: none; font-family: calibri, sans-serif; line-height: 18.39px">&#160;</span><b><span style="font-size: 12pt; font-family: calibri, sans-serif; line-height: 18.39px"><span class="ms-rteThemeForeColor-5-3" style="text-decoration: none">vsnprintf()</span>&#160;​</span></b></th>
<td class="ms-rteTableOddCol-default" rowspan="1">​Consider using a wrapper function that avoids the vargs construct and uses compile-time checks on the parameters passed into snprintf(). See example functions in the SeCoE&#160;Safe String library.&#160;&#160;</td></tr>
<tr class="ms-rteTableOddRow-default"><th class="ms-rteFontFace-5 ms-rteTableFirstCol-default" rowspan="1" colspan="1" style="font-size: 16px; text-align: left">​<span>realpath()</span></th>
<td class="ms-rteTableOddCol-default" rowspan="1">​continue to use realpath() but use NULL for the second parameter to force allocation of an appropriate sized buffer on the heap.</td></tr>
<tr class="ms-rteTableEvenRow-default"><th class="ms-rteTableFirstCol-default" rowspan="1" colspan="1" style="text-align: left"><span style="font-size: 16px; font-family: calibri">getwd()</span><br/></th>
<td class="ms-rteTableOddCol-default" rowspan="1">​use getcwd() instead because it checks the buffer size</td></tr>
<tr class="ms-rteTableFooterRow-default"><th class="ms-rteTableFooterFirstCol-default ms-rteForeColor-3" rowspan="1" colspan="1" style="text-decoration: none; text-align: left"><span style="text-decoration: none">​</span><b style="text-decoration: none"><span style="font-size: 12pt; font-family: calibri, sans-serif; line-height: 115%">wctomb()&#160;wcrtomb()&#160;wcstombs()<br/>wcsrtombs()&#160;wcsnrtombs()​</span></b></th>
<td class="ms-rteTableFooterOddCol-default" rowspan="1">​The wide-character to multi-byte string&#160;conversion routines can create buffer overflows, but currently no alternatives are provided. If it is determined that alternatives are needed for Intel code, these will be added to the SeCoE library extensions.&#160;</td></tr></tbody></table>
