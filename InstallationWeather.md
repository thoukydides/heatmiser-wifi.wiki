# Logging and Charting External Temperature #

Once charting of the thermostat data is working by following the [Web Interface Setup](InstallationWebInterface.md) it is possible to add external temperature data obtained from an online weather service.

## Select a Weather Service ##

Several free online weather services are supported. Choose one that meets your requirements...

<table border='0' cellspacing='20'>
<tr><td valign='top'>
<hr />
<h3>UK Met Office DataPoint</h3>
<img src='https://register.metoffice.gov.uk/WaveRegistrationClient/public/images/lg_mo.gif' width='200px'>

<i>The <a href='http://www.metoffice.gov.uk/datapoint'>UK Met Office DataPoint</a> datafeeds provide hourly observations available from ~122 locations around the UK.</i>

<i>Requires registration for a free account. The <a href='http://www.metoffice.gov.uk/about-us/legal/fair-usage'>fair use policy</a> allows for up to 5000 calls per day and 100 calls per minute which should be sufficient for most users.</i>
<td valign='top'>
<hr />
<h4>Service</h4>
<code>metoffice</code>

<h4>API Key</h4>

Visit <a href='http://register.metoffice.gov.uk/register/datapoint'>http://register.metoffice.gov.uk/register/datapoint</a> and register for an account (or add a Met Office DataPoint subscription to your existing account). Then visit <a href='http://www.metoffice.gov.uk/datapoint/support/API'>http://www.metoffice.gov.uk/datapoint/support/API</a> to obtain your API key.<br>
<br>
<h4>Location</h4>

The location must be specified as a location ID. A complete list can be obtained from <a href='http://datapoint.metoffice.gov.uk/public/data/val/wxobs/all/xml/sitelist?key=hourly&key=12345678-1234-1234-1234-123456789ABC'>http://datapoint.metoffice.gov.uk/public/data/val/wxobs/all/xml/sitelist?key=hourly&amp;key=12345678-1234-1234-1234-123456789ABC</a> where <code>12345678-1234-1234-1234-123456789ABC</code> should be replaced by the API key as obtained above.<br>
<br>
<tr><td valign='top'>
<hr />
<h3>Weather Underground</h3>
<img src='http://icons.wxug.com/logos/images/wundergroundLogo_4c_horz.jpg' width='200px'>

<i>The <a href='http://www.wunderground.com/weather/api'>Weather Underground API</a> provides observations from over 22,000 personal weather stations worldwide plus many official weather stations at airports and other locations.</i>

<i>Requires registration for a free 'developer' account. This allows for up to 500 calls per day and 10 calls per minute which should be sufficient for most users.</i>
<td valign='top'>
<hr />
<h4>Service</h4>
<code>wunderground</code>
<h4>API Key</h4>
Visit <a href='http://www.wunderground.com/weather/api'>http://www.wunderground.com/weather/api</a> to create an account to obtain an API Key (sixteen hexadecimal digits).<br>
<h4>Location</h4>
The location can be specified in several ways, including:<br>
<table><thead><th> <b>Value</b> </th><th> <b>Example</b> </th><th> <b>Description</b> </th></thead><tbody>
<tr><td> <i>country</i><code>/</code><i>city</i> </td><td> <code>England/Cottenham</code> </td><td> A named city </td></tr>
<tr><td> <i>latitude</i><code>,</code><i>longitude</i> </td><td> <code>52.288837,0.124287</code> </td><td> Specified latitude and longitude </td></tr>
<tr><td> <i>airport_code</i> </td><td> <code>EGSC</code> </td><td> <a href='http://en.wikipedia.org/wiki/List_of_airports_by_ICAO_code'>International Civil Aviation Organization (ICAO) airport code</a> </td></tr>
<tr><td> <code>pws:</code><i>pws_identifier</i> </td><td> <code>pws:ICAMBSCO1</code> </td><td> Personal Weather Station identifier </td></tr>
<tr><td> <code>autoip</code> </td><td> <code>autoip</code> </td><td> Automatically identify location from the IP address </td></tr></tbody></table>

<tr><td valign='top'>
<hr />
<h3>Yahoo! Weather</h3>
<img src='http://l.yimg.com/a/i/brand/purplelogo//uh/us/news-wea.gif' width='200px'>

<i>The <a href='http://developer.yahoo.com/weather'>Yahoo! Weather RSS Feed</a> provides worldwide weather information.</i>

<i>No registration is required.</i>
<td valign='top'>
<hr />
<h4>Service</h4>
<code>yahoo</code>
<h4>Location</h4>
The location must be specified as a WOEID. This can be found by browsing or searching for your city from the <a href='http://weather.yahoo.com/'>Yahoo! Weather</a> home page; the WOEID is the number that appears at the end of the resulting URL.<br>
<br>
For example, a search for <i>Cottenham</i> results in the URL <code>http://weather.yahoo.com/england/cambridgeshire/cottenham-16974/</code>, so the WOEID is <code>16974</code>.<br>
<tr><td valign='top'>
<hr />
<td valign='top'>
<hr />
<tr><td>

<h2>Test Basic Operation</h2>

Once the weather service has been selected, an API key obtained if appropriate (Met Office DataPoint or Weather Underground), and the location obtained in a suitable format, it is possible to test it by running:<br>
<pre><code><br>
~/heatmiser-wifi-read-only/bin/heatmiser_weather.pl -w wunderground -k 0123456789abcdef -g pws:ICAMBSCO1</code></pre>
where <code>wunderground</code> should be changed to identify the service being used, <code>0123456789abcdef</code> should be set to your API key (or omitted if using Yahoo! Weather), and <code>pws:ICAMBSCO1</code> should be replaced by your location.<br>
<br>
This should display the most recent weather observation:<br>
<blockquote><pre>
External temperature at 2012-04-29 18:15:52 was 14.0C</pre></blockquote>

is the service identifier,  should be replaced by the API key (or the line omitted if Yahoo! Weather are being used)<br>
<br>
<h2>Update the Configuration File</h2>

Once access to the weather service has been confirmed the configuration options should be added to the <code>/etc/heatmiser.conf</code> file:<br>
<pre><code><br>
HOST        heatmiser<br>
PIN         1234<br>
WSERVICE    wunderground<br>
WKEY        0123456789abcdef<br>
WLOCATION   pws:ICAMBSCO1</code></pre>
where <code>wunderground</code>, <code>0123456789abcdef</code> and <code>pws:ICAMBSCO1</code> should be replaced by the service, API key and location used above.<br>
<br>
By default the weather service is polled once for every 5 readings of the thermostats, i.e. every 5 minutes. This can be changed by adding a <code>WLOGRATE</code> entry to the <code>/etc/heatmiser.conf</code> file specifying the number of thermostat readings per poll of the external temperature. Be careful not to exceed any API limits otherwise access is likely to be blocked.<br>
<br>
If your thermostats are configured to display temperatures in Fahrenheit  then it is also necessary to add <code>WUNITS F</code> to the configuration file in order to obtain the external temperature in the same units.<br>
<br>
<h2>Restart the Daemon</h2>

Restart the daemon manually using:<br>
<br>
<pre><code><br>
sudo reload heatmiser_daemon</code></pre>

Check the <code>/var/log/heatmiser</code> file for any errors.<br>
<br>
Logging of external temperature data can be checked by reconnecting to MySQL:<br>
<pre><code><br>
mysql -u heatmiser heatmiser</code></pre>
and then viewing the contents of the <code>weather</code> table:<br>
<pre><code><br>
SELECT * FROM weather;</code></pre>
<blockquote><pre>
+---------------------+----------+<br>
| time                | external |<br>
+---------------------+----------+<br>
| 2012-04-29 18:15:52 |     14.0 |<br>
| 2012-04-29 18:20:43 |     14.3 |<br>
| 2012-04-29 18:25:34 |     14.5 |<br>
| 2012-04-29 18:30:46 |     14.6 |<br>
| 2012-04-29 18:35:56 |     14.4 |<br>
+---------------------+----------+<br>
5 rows in set (0.00 sec)</pre></blockquote>

As before, when done disconnect from the MySQL server:<br>
<pre><code><br>
QUIT;</code></pre>

Opening the web page in a web browser should now show a dashed black line for the external temperature.<br>
<br>
<h2>Import Historical Data</h2>

If Weather Underground is being used for the external temperature data then it is possible to retrieve historical temperature data. This is useful if the thermostat temperatures have been logged for a while before configuring a weather service to populate the database with corresponding external temperature data.<br>
<br>
To avoid using up the daily API call allowance required by the daemon it is recommended to create a second API key at <a href='http://www.wunderground.com/weather/api/d/edit.html'>http://www.wunderground.com/weather/api/d/edit.html</a>. Ensure that the <i>Yes, give me FULL access to one of the biggest historical weather databases on the web</i> option is selected when creating the key.<br>
<br>
Retrieve the historical temperature data using:<br>
<pre><code><br>
~/heatmiser-wifi-read-only/bin/heatmiser_history.pl -k 0123456789abcdef</code></pre>
where <code>0123456789abcdef</code> should be set to your new API key.<br>
<br>
Note that this will take a long time to run. Please be very patient. A 6 second delay is inserted between requesting each day's data to avoid exceeding the 10 calls per minute API limit. Adding thousands of new rows to the database will also take a while.<br>
<br>
It is safe to re-run the script to ensure that all available historical data has been imported.