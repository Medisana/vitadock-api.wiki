Access via /data/rt_pulse

### Main values

<table>
 <tr>
  <td>
  <b>
Friendly Name</b>
  </td>
  <td>
  <b>
Parameter name</b>
  </td>
  <td>
  <b>
Description</b>
  </td>
  <td>
  <b>
Type</b>
  </td>
  <td>
  <b>
Comment</b>
  </td>
 </tr>

 <tr>
  <td>
  Pulse Array
  </td>
  <td>
  pulseArray
  </td>
  <td>
  Pulse in bpm as an array in a string with "," as the delimiter, one entry for each second (e.g. "100,101,105,110,120,125")
  </td>
  <td> 
String
  </td>
  <td>
The maximum length of the string is 3600x12 entries (i.e. 12 days worth of data). It is recommended to sync regularly, e.g., every hour.
  </td>
 </tr>
</table>