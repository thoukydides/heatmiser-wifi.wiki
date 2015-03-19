# Logging and Charting External Temperature #

Once charting of the thermostat data is working by following the [Web Interface Setup](InstallationWebInterface) it is possible to add external temperature data obtained from an online weather service.

## Select a Weather Service ##

Several free online weather services are supported. Choose one that meets your requirements...

<img src='https://register.metoffice.gov.uk/WaveRegistrationClient/public/images/lg_mo.gif' align=right>
### UK Met Office DataPoint ###

The <a href='http://www.metoffice.gov.uk/datapoint'>UK Met Office DataPoint</a> datafeeds provide hourly observations available from ~122 locations around the UK.

*Requires registration for a free account. The <a href='http://www.metoffice.gov.uk/about-us/legal/fair-usage'>fair use policy</a> allows for up to 5000 calls per day and 100 calls per minute which should be sufficient for most users.*

<table width="100%">
<tr valign=top><th>Service
<td><code>metoffice</code>
<tr valign=top><th>API Key
<td>Visit <a href='http://register.metoffice.gov.uk/register/datapoint'>http://register.metoffice.gov.uk/register/datapoint</a> and register for an account (or add a Met Office DataPoint subscription to your existing account). Then visit <a href='http://www.metoffice.gov.uk/datapoint/support/API'>http://www.metoffice.gov.uk/datapoint/support/API</a> to obtain your API key.
<tr valign=top><th>Location
<td>The location must be specified as a location ID. A complete list can be obtained from <a href='http://datapoint.metoffice.gov.uk/public/data/val/wxobs/all/xml/sitelist?key=hourly&key=12345678-1234-1234-1234-123456789ABC'>http://datapoint.metoffice.gov.uk/public/data/val/wxobs/all/xml/sitelist?key=hourly&amp;key=12345678-1234-1234-1234-123456789ABC</a> where <code>12345678-1234-1234-1234-123456789ABC</code> should be replaced by the API key as obtained above.
</table>

<img src='http://icons.wxug.com/logos/images/wundergroundLogo_4c_horz.jpg' align=right>
### Weather Underground ###

The <a href='http://www.wunderground.com/weather/api'>Weather Underground API</a> provides observations from over 22,000 personal weather stations worldwide plus many official weather stations at airports and other locations.

*Requires registration for a free 'developer' account. This allows for up to 500 calls per day and 10 calls per minute which should be sufficient for most users.*

<table width="100%">
<tr valign=top><th>Service
<td><code>wunderground</code>
<tr valign=top><th>API Key
<td>Visit <a href='http://www.wunderground.com/weather/api'>http://www.wunderground.com/weather/api</a> to create an account to obtain an API Key (sixteen hexadecimal digits).<br>
<tr><th valign=top>Location
<td>The location can be specified in several ways, including:
<table align=center><thead><th>Value<th>Example<th>Description</thead><tbody>
<tr><td> <i>country</i><code>/</code><i>city</i> </td><td> <code>England/Cottenham</code> </td><td> A named city </td></tr>
<tr><td> <i>latitude</i><code>,</code><i>longitude</i> </td><td> <code>52.288837,0.124287</code> </td><td> Specified latitude and longitude </td></tr>
<tr><td> <i>airport_code</i> </td><td> <code>EGSC</code> </td><td> <a href='http://en.wikipedia.org/wiki/List_of_airports_by_ICAO_code'>International Civil Aviation Organization (ICAO) airport code</a> </td></tr>
<tr><td> <code>pws:</code><i>pws_identifier</i> </td><td> <code>pws:ICAMBSCO1</code> </td><td> Personal Weather Station identifier </td></tr>
<tr><td> <code>autoip</code> </td><td> <code>autoip</code> </td><td> Automatically identify location from the IP address </td></tr></tbody></table>
</table>

<img src='http://l.yimg.com/a/i/brand/purplelogo/uh/us/news-wea.gif' align=right>
### Yahoo! Weather ###

The <a href='http://developer.yahoo.com/weather'>Yahoo! Weather RSS Feed</a> provides worldwide weather information.

*No registration is required.*

<table width="100%">
<tr valign=top><th>Service
<td><code>yahoo</code>
<tr valign=top><th>Location
<td>The location must be specified as a WOEID. This can be found by browsing or searching for your city from the <a href='http://weather.yahoo.com/'>Yahoo! Weather</a> home page; the WOEID is the number that appears at the end of the resulting URL.
<p>
For example, a search for <i>Cottenham</i> results in the URL <code>http://weather.yahoo.com/england/cambridgeshire/cottenham-16974/</code>, so the WOEID is <code>16974</code>.
</table>

## Test Basic Operation ##

Once the weather service has been selected, an API key obtained if appropriate (Met Office DataPoint or Weather Underground), and the location obtained in a suitable format, it is possible to test it by running:
```bash
~/heatmiser-wifi-read-only/bin/heatmiser_weather.pl -w wunderground -k 0123456789abcdef -g pws:ICAMBSCO1
```
where `wunderground` should be changed to identify the service being used, `0123456789abcdef` should be set to your API key (or omitted if using Yahoo! Weather), and `pws:ICAMBSCO1` should be replaced by your location.

This should display the most recent weather observation:
> ```
External temperature at 2012-04-29 18:15:52 was 14.0C
```

## Update the Configuration File ##

Once access to the weather service has been confirmed the configuration options should be added to the `/etc/heatmiser.conf` file:
```nginx
HOST        heatmiser
PIN         1234
WSERVICE    wunderground
WKEY        0123456789abcdef
WLOCATION   pws:ICAMBSCO1
```
where `wunderground`, `0123456789abcdef` and `pws:ICAMBSCO1` should be replaced by the service, API key and location used above.

By default the weather service is polled once for every 5 readings of the thermostats, i.e. every 5 minutes. This can be changed by adding a `WLOGRATE` entry to the `/etc/heatmiser.conf` file specifying the number of thermostat readings per poll of the external temperature. Be careful not to exceed any API limits otherwise access is likely to be blocked.

If your thermostats are configured to display temperatures in Fahrenheit then it is also necessary to add `WUNITS F` to the configuration file in order to obtain the external temperature in the same units.

## Restart the Daemon ##

Restart the daemon manually using:
```bash
sudo reload heatmiser_daemon
```

Check the `/var/log/heatmiser` file for any errors.

Logging of external temperature data can be checked by reconnecting to MySQL:
```bash
mysql -u heatmiser heatmiser
```
and then viewing the contents of the `weather` table:
```sql
SELECT * FROM weather;
```
> ```
+---------------------+----------+
| time                | external |
+---------------------+----------+
| 2012-04-29 18:15:52 |     14.0 |
| 2012-04-29 18:20:43 |     14.3 |
| 2012-04-29 18:25:34 |     14.5 |
| 2012-04-29 18:30:46 |     14.6 |
| 2012-04-29 18:35:56 |     14.4 |
+---------------------+----------+
5 rows in set (0.00 sec)
```

As before, when done disconnect from the MySQL server:
```sql
QUIT;
```

Opening the web page in a web browser should now show a dashed black line for the external temperature.

## Import Historical Data ##

If Weather Underground is being used for the external temperature data then it is possible to retrieve historical temperature data. This is useful if the thermostat temperatures have been logged for a while before configuring a weather service to populate the database with corresponding external temperature data.

To avoid using up the daily API call allowance required by the daemon it is recommended to create a second API key at http://www.wunderground.com/weather/api/d/edit.html. Ensure that the *Yes, give me FULL access to one of the biggest historical weather databases on the web* option is selected when creating the key.

Retrieve the historical temperature data using:
```bash
~/heatmiser-wifi-read-only/bin/heatmiser_history.pl -k 0123456789abcdef
```
where `0123456789abcdef` should be set to your new API key.

Note that this will take a long time to run. Please be very patient. A 6 second delay is inserted between requesting each day's data to avoid exceeding the 10 calls per minute API limit. Adding thousands of new rows to the database will also take a while.

It is safe to re-run the script to ensure that all available historical data has been imported.