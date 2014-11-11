> Deep Sleep Status: only move 0-1 times in 2 minutes (the saved data is 0)

> Sleep with slight movements: move 2-5 times in 2 minutes (the saved data is 1-2)

> Sleep with many movements: move 6-21 times in 2 minutes (the saved data is 3-10)

> Bad sleep: move 22 times or move in 2 minutes (the saved data is 11)


(sub model of [Tracker Sleep](DATA-MODEL-Vifit-Tracker-Sleep), contains no additional fields like measurementDate etc.)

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
  <u>Sleep quality</u>
  </td>
  <td>
  sleep_quality
  </td>
  <td>
  Sleep quality (number of movements / min), lower is better
  </td>
  <td>
 Integer
  </td>
  <td>
Number of movements per minute, usually between 0 (deep sleep) and 11 (lots of movements, bad sleep)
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
Start time of sleep (in minutes, starting at 0:00am UTC of that day)
  </td>
  <td>
Integer
  </td>
  <td>
  Range: 0-1439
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
  Range: 1-1440
  </td>
 </tr>
</table>