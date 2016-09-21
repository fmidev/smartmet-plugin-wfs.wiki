
The table below provides the param structure.

<b>Parameter Structure</b>
<table>
<tr>
<th> Name </th>
<th> Type </th>
<th colspan="2"> Description </th> 
</tr>
<tr><td>name</td><td> string</td> <td colspan="2"> The name of the parameter. The name comparison is case insensitive.</td> </tr>
<tr><td>title</td> <td>string with translations </td> <td colspan="2"> The title of the parameter.</td> </tr>
<tr><td>abstract</td> <td> string with translations</td><td colspan="2"> A more detailed description of the parameter.</td> </tr>
<tr><td rowspan="27">xmlType</td><td rowspan="27"> string</td><td colspan="2">The XML type of the parameter used when the request is in the XML format. The "xmlType" attribute can have one of the following values. </td> </tr>
<tr><td><b>Value</b></td><td><b>Description</b></td></tr> 
<tr><td>xsi:byte</td><td>-128 .. 127</td></tr> 
<tr><td>xsi:short</td><td>-32768 ..32767</td></tr> 
<tr><td>xsi:int</td><td> -2147483648 .. 2147483647</td></tr> 
<tr><td>xsi:long</td><td>-9223372036854775808 .. 9223372036854775807</td></tr> 
<tr><td>xsi:integer</td><td>-9223372036854775808 .. 9223372036854775807</td></tr> 
<tr><td>xsi:unsignedByte</td><td>o.. 255</td></tr> 
<tr><td>xsi:unsignedShort</td><td> 0 .. 65535</td></tr> 
<tr><td>xsi:unsignedInt</td><td>0 .. 4294967295 </td></tr> 
<tr><td>xsi:unsignedLong</td><td>0 .. 18446744073709551615 </td></tr> 
<tr><td>xsi:unsignedInteger</td><td>0 .. 18446744073709551615</td></tr> 
<tr><td>xsi:negativeInteger</td><td>-9223372036854775808 .. -1</td></tr> 
<tr><td>xsi:nonNegativeInteger</td><td>0 .. 18446744073709551615</td></tr> 
<tr><td>xsi:nonPositiveInteger</td><td>-9223372036854775808 .. 0</td></tr> 
<tr><td>xsi:positiveInteger</td><td>0 .. 18446744073709551615</td></tr> 
<tr><td>xsi:float</td><td></td></tr> 
<tr><td>xsi:double</td><td></td></tr> 
<tr><td>xsi:dateTime</td><td>ISO time format</td></tr> 
<tr><td>gml:NameList</td><td>A space separated list of names</td></tr>
<tr><td>gml:doubleList</td><td>A space separated list of of floating point values</td></tr>
<tr><td>gml:integerList</td><td>A space separated list of integer values</td></tr>
<tr><td>gml:pos</td><td>gml:DirectPositionType</td></tr> 
<tr><td>gml:integerList</td><td>A space separated list of integer values</td></tr>
<tr><td>gml:pos</td><td>gml:DirectPositionType</td></tr> 
<tr><td>gml:Envelope</td><td>gml:EnvelopeType</td></tr>
<tr><td>xsi:language</td><td>A language code</td></tr> 
<tr><td>type</td><td>string </td> <td colspan="2">The parameter type description. </td> </tr>
<tr><td>minOccurs</td><td>unsigned integer</td> <td colspan="2">The minimum number of the occurrences that are required for the parameter. The default value is "0". </td></tr>
<tr><td>maxOccurs</td><td>unsigned integer</td> <td colspan="2">The maximum number of the occurrences that are required for the parameter. The default value is "1". </td></tr>
<tr><td>lowerLimit</td><td>as specified by type </td> <td colspan="2">The lowest value allowed for the parameter. If the value in the request is lower than the specified value then the parameter value is rejected. </td> </tr>
<tr><td>upperLimit</td><td>as specified by type </td> <td colspan="2">The highest value allowed for the parameter. If the value in the request is higher than the specified value then the parameter value is rejected. </td> </tr>
<tr><td>conflictsWith</td><td>string</td> <td colspan="2">The minimum number of the occurrences that are required for the parameter. The default value is "0". </td></tr>
<tr><td>maxOccurs</td><td>unsigned integer</td> <td colspan="2">This attribute specifies the names of the parameters that cannot be used together with the current parameter. </td></tr>




<tr><td></td> <td> </td> <td colspan="2"> </td> </tr>
<tr><td></td> <td> </td> <td colspan="2"> </td> </tr>
<tr><td></td> <td> </td> <td colspan="2"> </td> </tr>
<tr><td></td> <td> </td> <td colspan="2"> </td> </tr>
</table>

