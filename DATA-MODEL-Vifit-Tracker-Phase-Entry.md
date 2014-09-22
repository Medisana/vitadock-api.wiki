(sub model of [Tracker Phase](DATA-MODEL-Vifit-Tracker-Phase), contains no additional fields like measurementDate etc.)

### Main Values

TrackerPhasesEntry is an optimized version of [TrackerActivityEntry](DATA-MODEL-Vifit-Activity-Entry) and [TrackerSleepQuality](DATA-MODEL-Vifit-Sleep-Quality) where similar measurements are grouped together.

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
<u>Type</u>
  </td>
  <td>
  type
  </td>
  <td>
Type of activity (sleep, idle, walk, run)
  </td>
  <td> 
String
  </td>
  <td>
  "sleep", "idle", "walk", "run"
  </td>
 </tr>

<tr>
  <td>
Calories
  </td>
  <td>
calories
  </td>
  <td>
Total number of calories of this phase
  </td>
  <td>
 Float
  </td>
  <td>
  </td>
 </tr>

 <tr>
  <td>
Steps
  </td>
  <td>
steps
  </td>
  <td>
Total number of steps of this phase (including running steps)
  </td>
  <td>
 
Integer
  </td>
  <td>
  </td>
 </tr>

 <tr>
  <td>
  Running Steps
  </td>
  <td>
  running_steps
  </td>
  <td>
Total number of steps done running of this phase
  </td>
  <td>
 Integer
  </td>
  <td>
  </td>
 </tr>
 <tr>
  <td>
Distance
  </td>
  <td>
  distance
  </td>
  <td>
Total distance walked/ran during of this phase
  </td>
  <td> 
Float
  </td>
  <td>
  </td>
 </tr>

<tr>
  <td>
  Sleep quality
  </td>
  <td>
  sleep_quality
  </td>
  <td>
  Average sleep quality (number of movements / min), lower is better
  </td>
  <td>
 Float
  </td>
  <td>
Number of movements per minute, usually between 0 (deep sleep) and 11 (lots of movements, bad sleep)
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
  Range: 1-1440 minutes
  </td>
 </tr>
  
  </td>
 </tr>
</table>