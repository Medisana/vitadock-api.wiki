https://cloud.vitadock.com/data/weather

Call includes parameters &lon=123&lat=456 (replace 123 with longitude and 456 with latitude). For the weather ID, see https://openweathermap.org/weather-conditions
(see also https://openweathermap.org/current )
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
 <tr><td><u>Sunrise</u></td><td>sunrise</td><td>Sunrise time</td><td>timestamp (UTC)</td><td>1369769524</td></tr>
 <tr><td><u>Sundown</u></td><td>sundown</td><td>Sundown time</td><td>timestamp (UTC)</td><td>1369821049</td></tr>
 <tr><td><u>ID</u></td><td>id</td><td>Weather ID</td><td>Integer</td><td>e.g., 804 for overcast clouds</td></tr>
 <tr><td><u>Temperature</u></td><td>temperature</td><td>Temperature in Kelvin</td><td>Integer</td><td>Range: 0+</td></tr>
 <tr><td><u>Humidity</u></td><td>humidity</td><td>Humidity in percent</td><td>Integer</td><td>Range: 0-100</td></tr>
 <tr><td><u>Pressure</u></td><td>pressure</td><td>Pressure in hPa</td><td>Integer</td><td></td></tr>
 <tr><td><u>Wind Speed</u></td><td>wind_speed</td><td>Wind speed in meter per second</td><td>Integer</td><td>Range:
 0+</td></tr>
 <tr><td><u>Wind Direction</u></td><td>wind_direction</td><td>Wind direction in degrees</td><td>Double</td><td>Range: 0.000 -
 359.999</td></tr>
 <tr><td><u>Rain</u></td><td>rain</td><td>Rain volume for the last 3 hours in mm</td><td>Integer</td><td>Range: 0+</td></tr>
<tr><td><u>Snow</u></td><td>snow</td><td>Snow volume for the last 3 hours in mm</td><td>Integer</td><td>Range: 0+</td></tr>
<tr><td><u>Cloudiness</u></td><td>cloudiness</td><td>Cloud coverage in percent</td><td>Integer</td><td>Range: 0-100</td></tr>
</table>
