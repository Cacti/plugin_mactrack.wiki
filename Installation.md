# Installation

This section covers some general installation instructions for plugins.

## Requirements

No other requirements than SNMP read community

###
Download latest version from [github](https://github.com/Cacti/plugin_mactrack),
unzip it and copy the resulting directory into <cacti_path>/plugins/mactrack.

Make sure the directory name is "mactrack".

## Overview

Cacti's poller by design calls every poller_ file within its directory. So every time cacti's poller runs, it calls poller_mactrack.php.

If you run Cacti's poller at 1 min interval, Cacti will check poller_mactrack and Mactrack will tell Cacti if it supposes to run or not.