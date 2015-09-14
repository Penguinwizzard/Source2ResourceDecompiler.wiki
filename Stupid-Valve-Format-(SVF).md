# Introduction

Stupid Valve Format, or SVF, is a format that was first introduced with the release of the Dota 2 Workshop Tools, the first public release of the Source 2 engine. The main purpose of the format is to standardize and consolidate most of Valve's formats; since its introduction, the number of binary release formats used in the source 2 engine has dropped to 3 (SVF, VPK, and VCS). It serves as an attempt to handle resource dependencies more smoothly, such that code in the engine only needs to reference a resource directly and all of the dependent resources will be properly loaded automatically.

The name comes from the early stages in reverse engineering it; the file format has some pretty stupid design decisions, and breaks a few guidelines for file format design that make it harder to deal with. As there is no magic number to guide naming intentions, as well as no official name given in any tools or symbols, Stupid Valve Format is the most commonly recognized and non-ambiguous name assigned to the format.

In practice, those identifying files in Valve games in the Source 2 engine should consider that things may be in SVF if they have a _c at the end of their extension (e.g. .vmdl_c, .vxml_c). This isn't a hard rule for either positive or negative identification; inspection of the data revealing the strings REDI, NTRO, RERL, or DATA would also indicate that it is likely SVF. Only a couple of variants of SVF are known to exist, and for brevity (and for lack of interest) we'll only cover the currently released version here.

# Binary Format
## Header
(Don't look at how I formatted this too closely)
<table>
<tr>
<th>-</th>
<td><sup>0x00</sup></td><td><sup>0x01</sup></td><td><sup>0x02</sup></td><td><sup>0x03</sup></td>
<td><sup>0x04</sup></td><td><sup>0x05</sup></td><td><sup>0x06</sup></td><td><sup>0x07</sup></td>
<td><sup>0x08</sup></td><td><sup>0x09</sup></td><td><sup>0x0A</sup></td><td><sup>0x0B</sup></td>
<td><sup>0x0C</sup></td><td><sup>0x0D</sup></td><td><sup>0x0E</sup></td><td><sup>0x0F</sup></td>
</tr>
<tr>
<td><sup>0x00</sup></td>
<td colspan=4>file length*</td>
<td colspan=4>unknown, usually 0x0C</td>
<td colspan=4>unknown</td>
<td colspan=4>number of lumps</td>
</tr>
<tr>
<td><sup>0x10</sup></td>
</tr>
</table>