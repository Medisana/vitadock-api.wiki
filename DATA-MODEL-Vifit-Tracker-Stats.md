(access with tracker/stats)

TrackerStats are generated / refreshed whenever new [Tracker Activity](DATA-MODEL-Vifit-Tracker-Activity) / [Tracker Sleep](DATA-MODEL-Vifit-Tracker-Sleep) data is uploaded to the server. The measurementDate is / must be set to 0:00am UTC of the day that corresponds to the measurements.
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
  <u>Duration activity</u>
  </td>
  <td>
  duration_activity
  </td>
  <td>
  Sum of all activity duration in minutes
  </td>
  <td>
 Integer
  </td>
  <td>
  Range: 1-1440 minutes
  </td>
 </tr>

 <tr>
  <td>
  <u>Duration sleep</u>
  </td>
  <td>
  duration_sleep
  </td>
  <td>
  Total sleep duration in minutes
  </td>
  <td>
 Integer
  </td>
  <td>
  Range: 1-1440 minutes
  </td>
 </tr>


<tr>
  <td>
  <u>Excellent sleep quality duration</u>
  </td>
  <td>
  excellent_sleep_quality_duration
  </td>
  <td>
  Total sleep duration with an excellent sleep quality
  </td>
  <td>
 Integer
  </td>
  <td>
  Range: 1-1440 minutes
  </td>
 </tr>



<tr>
  <td>
  <u>Good sleep quality duration</u>
  </td>
  <td>
  good_sleep_quality_duration
  </td>
  <td>
  Total sleep duration with a good sleep quality
  </td>
  <td>
 Integer
  </td>
  <td>
  Range: 1-1440 minutes
  </td>
 </tr>

<tr>
  <td>
  <u>Medium sleep quality duration</u>
  </td>
  <td>
  medium_sleep_quality_duration
  </td>
  <td>
  Total sleep duration with a medium sleep quality
  </td>
  <td>
 Integer
  </td>
  <td>
  Range: 1-1440 minutes
  </td>
 </tr>

<tr>
  <td>
  <u>Bad sleep quality duration</u>
  </td>
  <td>
  bad_sleep_quality_duration
  </td>
  <td>
  Total sleep duration with a bad sleep quality
  </td>
  <td>
 Integer
  </td>
  <td>
  Range: 1-1440 minutes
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
Total movements during that sleep
  </td>
  <td>
Integer
  </td>
 </tr>
</table>