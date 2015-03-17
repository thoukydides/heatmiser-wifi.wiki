# Heatmiser Wi-Fi #

This project comprises a suite of [Perl](http://www.perl.org/) libraries for communicating with [Heatmiser Wi-Fi thermostats](http://www.heatmiser.co.uk/web/index.php/wifi-thermostats) together with a collection of optional clients:
  * A daemon for logging the temperature and activity of the thermostat(s) to a [MySQL](http://dev.mysql.com/) database. This can optionally also record external temperatures obtained from an online weather service ([UK Met Office](http://www.metoffice.gov.uk/datapoint), [Weather Underground](http://www.wunderground.com/weather/api) or [Yahoo! Weather](http://developer.yahoo.com/weather)).
  * A web interface for generating charts of the logged temperature, heating and hot water activity.
  * A plugin for [SiriProxy](https://github.com/plamoni/SiriProxy) that allows voice control of the thermostat(s) from iPhone and iPad devices.<br><font color='red'>Note: SiriProxy does not currently work with iOS 7; see <a href='https://github.com/plamoni/SiriProxy/issues/542'>SiriProxy issue 542 on GitHub</a> for details.</font>
<ul><li>A utility to keep the thermostats' clocks synchronised, including summer time (daylight saving time) changes.</li></ul>

<b>Read the <a href='Installation.md'>Installation Instructions</a> to get started.</b>

<p align='center'> <img src='http://heatmiser-wifi.googlecode.com/svn/wiki/architecture.png'>

This software has been developed on Ubuntu Linux versions 10.04.3 LTS and 12.04 LTS with Heatmiser PRT-TS WiFi and PRTHW-TS WiFi RF thermostats. It should work with most other Linux distributions (including Debian Raspbian "wheezy" on the <a href='http://www.raspberrypi.org/'>Raspberry Pi</a>) and any mixture of Heatmiser Wi-Fi thermostat models (PRT-TS WiFi, PRT-TS WiFi RF, PRTHW-TS WiFi, PRTHW-TS WiFi RF and PRT-ETS WiFi). It does <b>not</b> support hot-water only models (DT-TS WiFi or DT-TS WiFi RF), the newer Neo models, or any of the wired variants (including Multi-Link or Netmonitor).<br>
<br>
<p align='center'> <img src='http://heatmiser-wifi.googlecode.com/svn/wiki/chart-ipad-with-siri.png' width='750px'>

<hr />

<table width='100%' border='0><tr'>
<td> <br>
<td align='right' valign='top'> <sub>© Copyright 2011, 2012, 2013 Alexander Thoukydides</sub>