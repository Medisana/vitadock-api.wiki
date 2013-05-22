(access with tracker/sleep)

### Main Values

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
  <u>
Sleep quality</u>
  </td>
  <td>
sleep_quality
  </td>
  <td>
Sleep quality (number of movements / 2), lower is better
  </td>
  <td>
 Array of Integers
  </td>
  <td>
Number of movements / 2, e.g. 0 (deep sleep, 0-1 movements), 1-2 (2-5 movements), 3-10 (6-21 movements), 11 (bad sleep, 22+ movements). E.g. [0, 5, 11, 21, 22, 22, 5, 2], one entry for each 2 minutes
  </td>
 </tr>
 <tr>
  <td>
  <u>Duration</u>
  </td>
  <td>
  duration
  </td>
  <td>
  Duration in minutes
  </td>
  <td>
 Integer
  </td>
  <td>
  Range: 2-TODO minutes
  </td>
 </tr>
 <tr>
  <td>
  <u>Start time</u>
  </td>
  <td>
  start_time
  </td>
  <td>
Start time of sleep
  </td>
  <td>
Datetime
  </td>
  <td>
  
  </td>
 </tr>
</table>
