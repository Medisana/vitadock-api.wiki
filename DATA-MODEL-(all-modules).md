# Data types

<table>
<tr><th>Type</th><th>Description</th><th>Format</th><th>Example</th></tr>
<tr><td>GUID</td><td>36 characters</td><td>Standard GUID/UUID format</td><td>936DA01F-9ABD-4D9D-80C7-02AF85C822A8</td></tr>
<tr><td>Date</td><td>Day</td><td>yyyy-MM-dd</td><td>e.g. 2013-05-17</td></tr>
<tr><td>Datetime</td><td>Timestamp (UTC) in ms</td><td>Integer</td><td>e.g. 1342110577428 for Thu, 12 Jul 2012 18:29:37 GMT+2 (*)</td></tr>
<tr><td>String</td><td> </td><td> </td><td>This is a string.</td></tr>
<tr><td>Float</td><td> </td><td> </td><td>36.8</td></tr>
<tr><td>Integer</td><td>non-negative number</td><td> </td><td>123</td></tr>
</table>

*http://www.epochconverter.com/


# Required Values for requests

-	All underlined values have to be provided with each POST
-	All other values are optional, if they have no value (e.g. measurement not taken, user skipped manual entry etc.) they should not be set to some default value but instead be skipped when posting the JSON object
-	"Main values" describe values that can be created 
-	Additional values are optional values that can be entered by the user, calculated out of the measurements or retrieved from the user settings 

### General values

_Data present in each type of measurement across all modules cases. See exceptions!_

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
  Uuid
  </td>
  <td>
  id
  </td>
  <td>
  Unique identifier of an entry
  </td>
  <td>
 
GUID
  </td>
  <td>
  ID is created by the server when
  receiving the entry.
  </td>
 </tr>
 <tr>
  <td><u>
Timestamp of
  measurement (miliseconds)</u>
  </td>
  <td>
measurement_date
  </td>
  <td>
  Timestamp (UTC, milliseconds) at which measurement
  was performed. Set by iOS device
  </td>
  <td>
 
DateTime
  </td>
  <td>
  </td>
 </tr>
 <tr>
  <td>
  Timestamp (milliseconds) of last update
  </td>
  <td>
  updated_date
  </td>
  <td>
  Timestamp (UTC, milliseconds) at which result was
  transmitted to the server.
  </td>
  <td> 
DateTime
  </td>
  <td>
  This timestamp (milliseconds) will be used to sync
  latest measurements and is set by the server.
  </td>
 </tr>
 <tr>
  <td>
 
Version
  </td>
  <td>
  version
  </td>
  <td>
Specifies the number of changes on this entry
  </td>
  <td>
 
Integer
  </td>
  <td>
1: Initial version
  </td>
 </tr>
 <tr>
  <td>
 
Active flag
  </td>
  <td>
  active
  </td>
  <td>
  Flag to specify if the specific item is
  active or if it was marked for removal on the server
  </td>
  <td>
 
Boolean
  </td>
  <td>
  true: normal entry
  false: this entry was deleted
  </td>
 </tr>
</table>

### Additional values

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
  Activity status <sup>1.)</sup>
  </td>
  <td>
  activity_status
  </td>
  <td>
  Activity status. Part of a user's
  comments for the current measurement
  </td>
  <td>
 
Integer
  </td>
  <td>
  0: sick
  1: resting
  2: normal
  3: active/sports
  </td>
 </tr>
 <tr>
  <td>
  Mood <sup>1.)</sup>
  </td>
  <td>
  mood
  </td>
  <td>
  Mood. Part of a user's comment for
  the current measurement
  </td>
  <td>
 
Integer
  </td>
  <td>
  0: happy
  1: neutral
  2: sad
  </td>
 </tr>
 <tr>
  <td>
  Meal status <sup>1.) 2.)</sup>
  </td>
  <td>
  meal_status
  </td>
  <td>
  Meal status. Part of a user's
  comments for the current measurement
  </td>
  <td>
 
Integer
  </td>
  <td>
  0: no meal / before meal
  1: after meal
  </td>
 </tr>
 <tr>
  <td>
  Note <sup>1.)</sup>
  </td>
  <td>
  note
  </td>
  <td>
  Textual comment. Part of a user's
  comments for the current measurement
  </td>
  <td>
 
String
  </td>
  <td>
  Maximum length of string is 512
  characters
  </td>
 </tr>
 <tr>
  <td>
  Module serial ID
  </td>
  <td>
  module_serial_id
  </td>
  <td>
  Serial number of the corresponding
  hardware module that measured the value (optional)
  </td>
  <td>
 
String
  </td>
  <td>
  Maximum length of string is 32
  characters
  </td>
 </tr>
</table>


<sup>
1.) 
</sup>Does not apply for
GlucoDockInsulin and GlucoDockMeal

<sup>
2.) 
</sup>Does not apply for
ThermoDock, CardioDock

