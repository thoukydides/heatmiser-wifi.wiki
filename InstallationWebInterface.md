# Logging to a Database #

Once rudimentary communication with the thermostat has been confirmed by following the [Basic Setup](InstallationBasic.md) it is possible to setup the daemon that periodically logs the thermostat's status to a database for later charting.

## Install MySQL ##

Check that MySQL is installed using:
```sh

mysql -V```
If it is already installed then it should output something like:
<blockquote><pre>
mysql  Ver 14.14 Distrib 5.1.41, for debian-linux-gnu (x86_64) using readline 6.1</pre></blockquote>

If this is not shown then install it using:
```sh

sudo apt-get update
sudo apt-get install mysql-server```

## Create a MySQL User ##

By default the daemon connects to a MySQL database called `heatmiser` as a local user also called `heatmiser`. These both needs to be created. Connect to the MySQL server using:
```sh

mysql -u root -p```
Enter the MySQL `root` password when prompted. This password is selected during the initial installation of MySQL and may be different to the main `root` account password. Then create the database and user:
```sql

CREATE DATABASE heatmiser;
CREATE USER 'heatmiser'@'localhost';
GRANT ALL ON heatmiser.* TO 'heatmiser'@'localhost';
QUIT;```
This can be tested by reconnecting to the MySQL server as the new user:
```sh

mysql -u heatmiser heatmiser```
It should not be necessary to enter a password. The databases can be listed using:
```sql

SHOW DATABASES;```
<blockquote><pre>
+--------------------+<br>
| Database           |<br>
+--------------------+<br>
| information_schema |<br>
| heatmiser          |<br>
+--------------------+<br>
2 rows in set (0.00 sec)</pre></blockquote>
The access permissions for the `heatmiser` user can be checked using:
```sql

SHOW GRANTS FOR 'heatmiser'@'localhost';```
<blockquote><pre>
+------------------------------------------------------------------+<br>
| Grants for heatmiser@localhost                                   |<br>
+------------------------------------------------------------------+<br>
| GRANT USAGE ON *.* TO 'heatmiser'@'localhost'                    |<br>
| GRANT ALL PRIVILEGES ON heatmiser.* TO 'heatmiser'@'localhost' |<br>
+------------------------------------------------------------------+<br>
2 rows in set (0.00 sec)</pre></blockquote>
Finally, disconnect from the MySQL server:
```sql

QUIT;```

## Install the Daemon ##

Ensure that Upstart is installed using:
```sh

sudo apt-get update
sudo apt-get install upstart```

Create a symbolic link to the daemon script and copy the `upstart` configuration used to control it (`upstart` does not properly support symbolic links):
```sh

sudo ln -s ~/heatmiser-wifi-read-only/bin/heatmiser_daemon.pl /usr/local/bin/heatmiser_daemon
sudo cp ~/heatmiser-wifi-read-only/bin/heatmiser_daemon.conf /etc/init/heatmiser_daemon.conf
sudo ln -s /lib/init/upstart-job /etc/init.d/heatmiser_daemon```

Start the daemon manually using:

```sh

sudo start heatmiser_daemon```

If this worked successfully then the `/var/log/heatmiser` file should contain:
<blockquote><pre>
>>>> heatmiser_daemon started >>>></pre></blockquote>

If any errors are displayed either in the terminal or in the log file then they need to be resolved before continuing.

The daemon should automatically create the database tables that it requires. These can be checked by reconnecting to MySQL:
```sh

mysql -u heatmiser heatmiser```
It should not be necessary to enter a password. The database tables can be listed using:
```sql

SHOW TABLES;```
This should list five tables:
<blockquote><pre>
+---------------------+<br>
| Tables_in_heatmiser |<br>
+---------------------+<br>
| comfort             |<br>
| events              |<br>
| settings            |<br>
| temperatures        |<br>
| timer               |<br>
+---------------------+<br>
5 rows in set (0.00 sec)</pre></blockquote>
The contents of these tables can be checked using commands similar to:```sql

SELECT * FROM settings;```
<blockquote><pre>
+------------+----------+-----------+<br>
| thermostat | name     | value     |<br>
+------------+----------+-----------+<br>
| heatmiser  | holiday  |           |<br>
| heatmiser  | mode     | heating   |<br>
| heatmiser  | version  | 1.2       |<br>
| heatmiser  | model    | PRT       |<br>
| heatmiser  | progmode | 5/2       |<br>
| heatmiser  | units    | C         |<br>
| heatmiser  | vendor   | Heatmiser |<br>
| heatmiser  | host     | heatmiser |<br>
+------------+----------+-----------+<br>
8 rows in set (0.00 sec)</pre></blockquote>

As before, when done disconnect from the MySQL server:
```sql

QUIT;```

By default the daemon logs the temperature every 60 seconds. This can be changed by adding a `LOGSECONDS` entry to the `/etc/heatmiser.conf` file specifying the interval in seconds between successive values.

# Plot Charts #

The final step of the installation is to set up a web page to plot charts of the temperature. The following instructions are for the default option of Apache; there are alternative instructions for [Nginx Installation](InstallationWebInterfaceNginx.md).

## Install Apache ##

If Apache is not already running then install it using:
```sh

sudo apt-get update
sudo apt-get install apache2```

Allow web pages to be served from `/home/*/public_html` directories using:
```sh

sudo a2enmod userdir```

Additional configuration is likely to be required if the `root` user is used; this is not recommended.

Ensure that the web server accepts symbolic links for running cgi-bin scripts. This involves editing `/etc/apache2/sites-available/default` and replacing `+SymLinksIfOwnerMatch` by `-SymLinksIfOwnerMatch +FollowSymLinks`. There will probably be a section of the file that resembles:
<pre>
ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/<br>
<Directory "/usr/lib/cgi-bin"><br>
AllowOverride None<br>
Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch<br>
Order allow,deny<br>
Allow from all<br>
<br>
<br>
Unknown end tag for </Directory><br>
<br>
</pre>
This should be changed to:
<pre>
ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/<br>
<Directory "/usr/lib/cgi-bin"><br>
AllowOverride None<br>
Options +ExecCGI -MultiViews -SymLinksIfOwnerMatch +FollowSymLinks<br>
Order allow,deny<br>
Allow from all<br>
<br>
<br>
Unknown end tag for </Directory><br>
<br>
</pre>

Restart Apache to use the new configuration using:
```sh

sudo /etc/init.d/apache2 reload```

## Install Web Page ##

Create a `cgi-bin` directory for the AJAX back-end script, and create a symbolic link from it to the location of the script:
```sh

sudo mkdir /usr/lib/cgi-bin/heatmiser
sudo ln -s ~/heatmiser-wifi-read-only/bin/heatmiser_cgi.pl /usr/lib/cgi-bin/heatmiser/ajax.pl```

Create a directory for the web page, and create a symbolic link to the HTML file:
```sh

mkdir ~/public_html
mkdir ~/public_html/heatmiser-wifi
ln -s ~/heatmiser-wifi-read-only/html/index.html ~/public_html/heatmiser-wifi/index.html```

If a different `cgi-bin` directory was used then it will probably be necessary to modify `index.html` with the correct URL to access it.

Download the jQuery JavaScript library to the same directory as the `index.html` file:
```sh

wget http://code.jquery.com/jquery-2.0.2.min.js -O ~/public_html/heatmiser-wifi/jquery-2.0.2.min.js```

Also download the Highcharts Highstock JavaScript library to the same directory:
```sh

wget http://code.highcharts.com/stock/1.3.2/highstock.src.js -O ~/public_html/heatmiser-wifi/highstock.js```

## View Web Page ##

Open the new web page in a web browser such as Chrome, Firefox, Internet Explorer or Safari. If Apache is running on a host called `webserver` then the URL should be something like `http://webserver/~user/heatmiser-wifi/`. For example, if both the server and browser are being run on a Raspberry Pi then the URL will be `http://localhost/~pi/heatmiser-wifi/`.

If everything has been installed correctly then this should draw a chart with the recent temperatures:

<p align='center'> <img src='http://heatmiser-wifi.googlecode.com/svn/wiki/chart-raspberrypi.png' /> </p>

If the page completely fails to load then it is likely to be due to Apache's configuration for `/home/*/public_html` directories. If the page loads but just displays an empty list of thermostats then either JavaScript is disabled in the web browser or the `.js` files have not been properly installed. If a **Loading...** message is displayed indefinitely then it is likely to be due to Apache's configuration for symbolic links to cgi-bin scripts. Either way, look at the last few lines of the `/var/log/apache2/error-log` file for clues.

The [Web Interface Legend](WebInterfaceLegend.md) explains the meaning of the different lines and flags that might be displayed on the chart.

External temperatures can be added to the chart by configuring use of an [Online Weather Service](InstallationWeather.md). Alternatively, setup [Automatic Time Synchronisation](InstallationTimeSync.md) to keep your thermostat's clock accurate and automatically adjust to the start and end of summer (daylight saving) time.