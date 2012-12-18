1	Data Model**

| Type      | Description                        | Format | Example |
| --------- | ---------------------------------- | ---------------------------- | --------------------------------------------------: |
|  GUID     |  36 characters                     |   Standard GUID/UUID format  |  936DA01F-9ABD-4D9D-80C7-02AF85C822A8               |
|  Datetime |  ms since 00:00:00 UTC, 1 Jan 1970 |   Long                       |  1341419290000 (for Wed, 04 Jul 2012 16:28:10 GMT) |
|  String   |                                    |                              |  This is a string.                                 |
|  Float    |                                    |                              |  36.8                                              |
|  Integer  |   non-negative number              |                              |  123                                               |


http://www.epochconverter.com/

**Data types
****
****Type-Description-Format-Example
**
GUID-36 characters-Standard GUID/UUID format-936DA01F-9ABD-4D9D-80C7-02AF85C822A8

Datetime-Timestamp (UTC)-Long (ms since Thu Jan 01 1970 01:00:00 GMT+0100)

-1328194539468



String-Variable length--This is a string.

Float-No --36.8

>

>
1.1	**Required Values**
-	All underlined values have to be provided with each POST
-	All other values are optional, if they have no value (e.g. measurement not taken, user skipped manual entry etc.) they should not be set to some default value but instead be skipped when posting the JSON object
-	“Main values” describe values that can be created 
-	Additional values are optional values that can be entered by the user, calculated out of the measurements or retrieved from the user settings 
2	**General**

Data present in each type of measurement across all modules cases. See exceptions!
**General Value/s
****
****Friendly Name-Parameter name-Description-Type-Comment
**
Uuid-id-Unique identifier of an entry-GUID-ID is created by the server when receiving the entry.

Timestamp of measurement-measurement_date-Timestamp (UTC) at which measurement was performed. Set by iOS device-DateTime-

Timestamp of last update-updated_date-Timestamp (UTC) at which result was transmitted to the server.-DateTime-This timestamp will be used to sync latest measurements and is set by the server.

Active flag-active-Flag to specify if the specific item is active or if it was marked for removal on the server-Boolean-true: normal entry

false: this entry was deleted
**Additional Values
****
****Friendly Name-Parameter name-Description-Type-Comment
**
Activity status 1.)-activity_status-Activity status. Part of a user’s comments for the current measurement-Integer-0: sick

1: resting

2: normal

3: active/sports

Mood 1.)-mood-Mood. Part of a user’s comment for the current measurement-Integer-0: happy

1: neutral

2: sad

Meal status 1.) 2.)-meal_status-Meal status. Part of a user’s comments for the current measurement-Integer-0: before meal

1: after meal

Note 1.)-note-Textual comment. Part of a user’s comments for the current measurement-String-Maximum length of string is 512 characters

Module serial ID-module_serial_id-Serial number of the corresponding hardware module that measured the value (optional)-String-Maximum length of string is 32 characters


1.)	Does not apply for GlucoDockInsulin and GlucoDockMeal
2.)	Does not apply for ThermoDock, CardioDock


