(sub model of [Tracker Activity](DATA-MODEL-Vifit-Tracker-Activity), contains no additional fields like measurementDate etc.)

Running_steps are added on top of steps, i.e. if someone walks 8000 steps and runs 2000 steps, "steps" would show 8000 and "running_steps" would show 2000 (instead of steps showing 10000 and running_steps showing 2000).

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
Calories</u>
  </td>
  <td>
calories
  </td>
  <td>
Calories
  </td>
  <td>
 Float
  </td>
  <td>
(excluding calculated basal metabolic rate)
  </td>
 </tr>
 <tr>
  <td>
  <u>
Steps</u>
  </td>
  <td>
steps
  </td>
  <td>
Number of steps (including running steps)
  </td>
  <td>
 
Integer
  </td>
  <td>
  </td>
 </tr>

 <tr>
  <td>
  <u>Running Steps</u>
  </td>
  <td>
  running_steps
  </td>
  <td>
Number of steps done running
  </td>
  <td>
 Integer
  </td>
  <td>
  </td>
 </tr>
 <tr>
  <td>
<u>Distance</u>
  </td>
  <td>
  distance
  </td>
  <td>
Distance walked/run
  </td>
  <td> 
Float
  </td>
  <td>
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
  Range: 15-1440
  </td>
 </tr>
</table>
