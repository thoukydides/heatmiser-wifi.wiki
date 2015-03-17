# Perl DCB Data Structure #

Data is transferred to or from the thermostat via a binary Device Control Block (DCB). For convenient manipulation the Perl scripts convert this to and from an internal data structure composed of nested hash and array references.

## All Thermostats ##

| **Primary Key** | **Secondary Key** | **Read/Write** | **Description** |
|:----------------|:------------------|:---------------|:----------------|
| `{config}` | `{progmode}` | R | Feature 12 (or 16 for RF models): Thermostat program mode (`5/2` or `7`) |
| `{dcblength}` |  |R | Length of the DCB in octets |
| `{enabled}` |  | R/W | Thermostat off (`0`) or on (`1`) |
| `{holiday}` | `{enabled}` | R/W | Home (`0`) or away (`1`) |
| `{holiday}` | `{time}` | R/W | End of holiday (`YYYY-MM-DD hh:mm:ss`), if `{enabled}` |
| `{keylock}` |  | R/W | Touch screen unlocked (`0`) or locked (`1`) |
| `{product}` | `{model}` | R |  Thermostat model (`DT`, `DT-E`, `PRT`, `PRT-E`, `PRTHW` or `TM1`) |
| `{product}` | `{vendor}` | R | Thermostat manufacturer (`Heatmiser` or `OEM`) |
| `{product}` | `{version}` | R | Thermostat version number (`#.#`) |
| `{time}` |  | R/W | The date and time (`YYYY-MM-DD hh:mm:ss`) |

## Heating Controllers ##

| **Primary Key** | **Secondary Key**  | **Read/Write** | **Description** |
|:----------------|:-------------------|:---------------|:----------------|
| `{config}` | `{caloffset}` | R | Calibration offset (`#####`) |
| `{config}` | `{locklimit}` | R | Feature 7 (or 11 for RF models): Temperature limit when locked (`0`...`10`) |
| `{config}` | `{optimumstart}` | R | Feature 10 (or 14 for RF models): Optimum start disabled (`0`) or maximum hours (`1`...`3`) |
| `{config}` | `{outputdelay}` | R | Feature 5: Output delay in minutes (`0`...`15`) |
| `{config}` | `{sensor}` | R | Feature 8 (or 12 for RF models): Sensor selection (`internal`, `remote`, `floor`, `internal + floor` or `remote + floor`) |
| `{config}` | `{switchdiff}` | R | Feature 2: Switching hysteresis (`0.5`, `1.0` or `1.5`) |
| `{config}` | `{units}` | R | Feature 1: Temperature format (`C` or `F`) |
| `{errorcode}` |  | R | Error code (`internal`, `floor`, or `remote`) or `undef` for none |
| `{frostprotect}` | `{enabled}` | R | Feature 3: Frost protection disabled (`0`) or enabled (`1`) |
| `{frostprotect}` | `{target}` | R/W | Feature 4: Frost protection temperature (`##`) |
| `{heating}` | `{hold}` | R/W | Hold time in minutes (`#####`) |
| `{heating}` | `{on}` | R | Heating off (`0`) or on (`1`) |
| `{heating}` | `{target}` | R/W | Target heating temperature (`##`) |
| `{rateofchange}` |  | R | Feature 11 (or 15 for RF models): Learnt rate of temperature rise in minutes/°C (`###`) |
| `{runmode}` |  | R/W | Heating operating mode (`heating` or `frost`) |
| `{temperature}` | `{remote}` | R | Remote temperature (`##.#`) or `undef` |
| `{temperature}` | `{floor}` | R | Floor temperature (`##.#`) or `undef` |
| `{temperature}` | `{internal}` | R | Internal air temperature (`##.#`) or `undef` |

| **Primary Key** | **Secondary Key** | **Tertiary Key** | **Quaternary Key** | **Read/Write** | **Description** |
|:----------------|:------------------|:-----------------|:-------------------|:---------------|:----------------|
| `{comfort}` | `[#]` | `[#]` | `{time}` | R/W | Start time for the comfort level (`hh:mm:00`) |
| `{comfort}` | `[#]` | `[#]` | `{target}` | R/W | Comfort level temperature (`##`) |
|  | (`0/1` for Weekday/Weekend <br> <code>0</code>...<code>6</code> for Monday...Sunday) <table><thead><th> (<code>0</code>...<code>3</code> index within the day) </th><th>  </th><th>  </th><th>  </th></thead><tbody></tbody></table>

<h2>Underfloor Heating Controllers</h2>

<table><thead><th> <b>Primary Key</b> </th><th> <b>Secondary Key</b> </th><th> <b>Read/Write</b> </th><th> <b>Description</b> </th></thead><tbody>
<tr><td> <code>{floorlimit}</code> </td><td> <code>{floormax}</code> </td><td> R/W </td><td> Feature 9 (or 13 for RF models): Floor temperature limit (<code>##</code>) </td></tr>
<tr><td> <code>{floorlimit}</code> </td><td> <code>{limiting}</code> </td><td> R </td><td> In floor limit state (<code>1</code>) or not (<code>0</code>) </td></tr></tbody></table>

<h2>Hot Water Controllers</h2>

<table><thead><th> <b>Primary Key</b> </th><th> <b>Secondary Key</b> </th><th> <b>Read/Write</b> </th><th> <b>Description</b> </th></thead><tbody>
<tr><td> <code>{awaymode}</code> </td><td>  </td><td> R/W </td><td> Hot water operating mode (<code>home</code> or <code>away</code>) </td></tr>
<tr><td> <code>{hotwater}</code> </td><td> <code>{boost}</code> </td><td> R/W </td><td> Boost time in minutes (<code>#####</code>) </td></tr>
<tr><td> <code>{hotwater}</code> </td><td> <code>{on}</code> </td><td> R/W </td><td> Hot water off (<code>0</code>), on (<code>1</code>) or let timer run (<code>undef</code>, for W only) </td></tr></tbody></table>

<table><thead><th> <b>Primary Key</b> </th><th> <b>Secondary Key</b> </th><th> <b>Tertiary Key</b> </th><th> <b>Quaternary Key</b> </th><th> <b>Read/Write</b> </th><th> <b>Description</b> </th></thead><tbody>
<tr><td> <code>{timer}</code> </td><td> <code>[#]</code> </td><td> <code>[#]</code> </td><td> <code>{on}</code> </td><td> R/W </td><td> Start time for the hot water (<code>hh:mm:00</code>) </td></tr>
<tr><td> <code>{timer}</code> </td><td> <code>[#]</code> </td><td> <code>[#]</code> </td><td> <code>{off}</code> </td><td> R/W </td><td> End time for the hot water (<code>hh:mm:00</code>) </td></tr>
<tr><td>  </td><td> (<code>0/1</code> for Weekday/Weekend <br> <code>0</code>...<code>6</code> for Monday...Sunday) </td><td> (<code>0</code>...<code>3</code> index within the day) </td><td>  </td><td>  </td><td>  </td></tr></tbody></table>

<h2>Notes</h2>

<ul><li>The Perl scripts represent dates and times as strings using the same format as SQL. Specifically, the current time and end of holiday are in <code>DATETIME</code> (<code>YYYY-MM-DD HH:MM:SS</code>) format, and programmed comfort levels and hot water timers are in <code>TIME</code> (<code>HH:MM:SS</code>) format.<br>
</li><li>Boolean values are represented by <code>0</code> (off/disabled) and <code>1</code> (on/enabled).<br>
</li><li>Enumerated values (other than boolean) are generally represented by text strings. However, if the DCB contains an unrecognised value then its raw numeric value is used instead.<br>
</li><li>Temperatures are specified in the configured units (Feature 1). The learnt rate of temperature change (Feature 11, or 15 for RF models) is always in minutes/°C.<br>
</li><li>Many settings (including most of the 'Features') cannot be set remotely; they must be adjusted via the thermostat's touchscreen.