# Basic Setup #

## Download the Software ##

First ensure that [Git](http://git-scm.com/) is [installed](https://help.github.com/articles/set-up-git/):
```bash
sudo apt-get update
sudo apt-get install git
```

Then use it to download the current version of this software:
```bash
git clone https://github.com/thoukydides/heatmiser-wifi.git ~/heatmiser-wifi-read-only
```

The example commands in these instructions assume that the files are checked out to `~/heatmiser-wifi-read-only`. Replace the path as appropriate.

## Install Perl ##

Check that Perl version 5 is installed using:
```bash
perl -v
```

If it is already installed then it should output something like:
> ```
This is perl 5, version 14, subversion 2 (v5.14.2) built for arm-linux-gnueabihf-thread-multi-64int
(with 75 registered patches, see perl -V for more detail)

> Copyright 1987-2011, Larry Wall

> Perl may be copied only under the terms of either the Artistic License or the
GNU General Public License, which may be found in the Perl 5 source kit.

> Complete documentation for Perl, including FAQ lists, should be found on
this system using "man perl" or "perldoc perl".  If you have access to the
Internet, point your browser at http://www.perl.org/, the Perl Home Page.
```

Otherwise install it using:
```bash
sudo apt-get update
sudo apt-get install perl5
```

Ensure that essential Perl packages are installed. For fully featured systems use:
```bash
sudo apt-get install build-essential libxml-simple-perl libjson-perl
sudo cpan CGI Cwd DBI File::HomeDir Getopt::Std IO::Socket JSON LWP::UserAgent Proc::Daemon Proc::PID::File Time::HiRes XML::Simple
```

Answer `yes` to any questions about whether the tool should configure itself and choose mirror sites automatically.

On smaller platforms such as the [Raspberry Pi](http://www.raspberrypi.org/) it may be preferable to use `cpanminus` instead:
```bash
curl -L http://cpanmin.us | perl - --sudo App::cpanminus
sudo apt-get install libxml-simple-perl
sudo cpanm CGI Cwd DBI File::HomeDir Getopt::Std IO::Socket JSON LWP::UserAgent Proc::Daemon Proc::PID::File Time::HiRes XML::Simple
```

However, some users have reported problems with its use. If it fails then use the `cpan` command listed above.

## Test Basic Operation ##

That should be all that's necessary for basic operation. Test the connection to the thermostat by running:
```bash
~/heatmiser-wifi-read-only/bin/heatmiser.pl -h heatmiser -p 1234
```
where `heatmiser` should be changed to the IP address or hostname of the thermostat, and `1234` should be changed to the PIN access code selected for the thermostat's Wi-Fi system protocol interface (as used by the iPhone/iPad and Android apps).

This should display the current status of the thermostat:
> ```
### heatmiser ###
Heatmiser PRT version 1.2
Thermostat is ON (heating mode)
Time 2011-12-12 10:36:18
Temperature 20.6 deg C (internal)
Target 21 deg C
Heating is ON
Feature 01: Temperature format        C
Feature 02: Switching differential  0.5 deg C
Feature 03: Frost protect             1
Feature 04: Frost temperature        12 deg C
Feature 05: Output delay              0 minutes
Feature 06: Comms #                 n/a
Feature 07: Temperature limit         0 deg C
Feature 08: Sensor selection        internal
Feature 09: Floor limit             n/a
Feature 10: Optimum start             3 hours
Feature 11: Rate of change           38 minutes / deg C
Feature 12: Program mode            5/2 day
Weekday   1: 07:00 21 deg C
          2: 20:00 15 deg C
Weekend   1: 07:00 21 deg C
          2: 20:00 15 deg C
```

</blockquote>

If a `Can't locate File/HomeDir.pm in @INC` (or similar) error is displayed then re-run the `cpan` or `cpanminus` command listed above. The error `Unable to create socket: Invalid argument` indicates that the hostname is wrong. The error `Incorrect PIN used` should be self explanatory.

## Configuration File ##

Once basic operation has been confirmed the hostname and PIN number should be placed in a text file called `/etc/heatmiser.conf`. This avoids the need to keep typing these settings, and also allows operation of the daemon that logs data from the thermostat. The file should contain:
```nginx
HOST        heatmiser
PIN         1234
```

where `heatmiser` and `1234` should be replaced by the hostname and PIN used above. Lines beginning with a hash character (#) are ignored, so can be used for comments.

(A space-separated list of hostnames can be used to support multiple thermostats.)

Check correct operation again by running the script, but without the hostname and PIN on the command line:
```bash
~/heatmiser-wifi-read-only/bin/heatmiser.pl
```

If everything is working properly then you can now setup the [Web Interface](InstallationWebInterface) to log the thermostat's operation and plot charts of the temperature. Alternatively, setup [Automatic Time Synchronisation](InstallationTimeSync) to keep your thermostat's clock accurate and automatically adjust to the start and end of summer (daylight saving) time. Or install the [SiriProxy Plugin](InstallationSiriProxy) to enable voice Control from an iPhone or iPad.