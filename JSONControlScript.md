# JSON Control Interface #

Sometimes it is necessary to use languages other than Perl, for example [SiriProxy](https://github.com/plamoni/SiriProxy) plugins must be written in [Ruby](http://www.ruby-lang.org). To assist integration of these scripts with other languages the `heatmiser_json.pl` script provides full read/write access to the thermostats via a [JavaScript Object Notation (JSON)](http://www.json.org/) encoding. If, however, it is not necessary to use a different language then the [Perl example script](PerlExampleScript.md) might be a better starting point.

## Reading from the Thermostat ##

The simplest usage of the script is to run it without any parameters:
```sh

~/heatmiser-wifi-read-only/bin/heatmiser_json.pl```

This reads the status from all configured thermostats and outputs the full contents of their Device Control Block (DCB) in JSON encoding:
<blockquote><pre>
{<br>
"heatmiser" : {<br>
"comfort" : [<br>
[<br>
{<br>
"target" : 18,<br>
"time" : "05:30:00"<br>
},<br>
{<br>
"target" : 17,<br>
"time" : "06:30:00"<br>
},<br>
{<br>
"target" : 21,<br>
"time" : "16:00:00"<br>
},<br>
{<br>
"target" : 15,<br>
"time" : "20:00:00"<br>
}<br>
],<br>
[<br>
{<br>
"target" : 21,<br>
"time" : "07:00:00"<br>
},<br>
{<br>
"target" : 15,<br>
"time" : "20:00:00"<br>
}<br>
]<br>
],<br>
"config" : {<br>
"caloffset" : 0,<br>
"locklimit" : 0,<br>
"optimumstart" : 3,<br>
"outputdelay" : 0,<br>
"progmode" : "5/2",<br>
"sensor" : "internal",<br>
"switchdiff" : 0.5,<br>
"units" : "C"<br>
},<br>
"dcblength" : 72,<br>
"enabled" : 1,<br>
"errorcode" : null,<br>
"frostprotect" : {<br>
"enabled" : 1,<br>
"target" : 12<br>
},<br>
"heating" : {<br>
"hold" : 0,<br>
"on" : 0,<br>
"target" : 21<br>
},<br>
"holiday" : {<br>
"enabled" : 0,<br>
"time" : "2013-06-20 18:05:00"<br>
},<br>
"keylock" : 0,<br>
"product" : {<br>
"model" : "PRT",<br>
"vendor" : "Heatmiser",<br>
"version" : 1.6<br>
},<br>
"rateofchange" : 81,<br>
"runmode" : "frost",<br>
"temperature" : {<br>
"floor" : null,<br>
"internal" : 22.2,<br>
"remote" : null<br>
},<br>
"time" : "2013-06-20 18:05:18"<br>
}<br>
}</pre></blockquote>

The keys of the top level object are the hostnames of the thermostats. Any `undef` values are converted to `null` in the JSON encoding.

The DCB for a single thermostat can be read by specifying an `-h` parameter with the IP address or hostname of the thermostat.

## Writing to the Thermostat ##

If any parameters are passed to the script (other than the `-h` and `-p` options) then they are parsed as items to write to the thermostat in JSON format. For example, to set the thermostat to 21 degrees:
```sh

~/heatmiser-wifi-read-only/bin/heatmiser_json.pl '{"heating":{"target":21}}'```

To ensure that the thermostat is active it should also be switched on (`"enabled":1`), set to normal heating mode (`"runmode":"heating"`) instead of frost protection, and any holiday cancelled (`"holiday":{"enabled":0}`):
```sh

~/heatmiser-wifi-read-only/bin/heatmiser_json.pl '{"enabled":1,"runmode":"heating","holiday":{"enabled":0},"heating":{"target":21}}'```

This writes the same setting to all configured thermostats. To control a single thermostat specify an `-h` parameter with the required IP address or hostname.

The updated status of each thermostat is read after writing the specified settings and the full contents of their Device Control Block (DCB) output in JSON encoding.

Note that only some of the settings can be written via the thermostat's Wi-Fi system protocol interface.

## Further Information ##

Hopefully this provides sufficient information to be able to use this script for interrogating or controlling the thermostats from other languages. The [thermostat.rb](https://code.google.com/p/heatmiser-wifi/source/browse/trunk/siriproxy/lib/thermostat.rb) file from the SiriProxy plugin gives an example of how it can be used from Ruby. Refer to the [Heatmiser V3 System Protocol documentation](HeatmiserProtocol.md) and [Perl DCB data structure documentation](PerlDCBDataStructure.md) for details of all the settings and status that can be read or written.