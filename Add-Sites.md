One of the mandatory steps to start setting Mactrack up is to create sites where we are going to allocate our Mactrack devices.

![Add Site](https://github.com/cacti/plugin_mactrack/blob/develop/docs/images/mactrack_wiki_sites-1.png)

Now the next step is to import some existing Cacti devices into Mactrack

![Import#1](https://github.com/cacti/plugin_mactrack/blob/develop/docs/images/mt_import_device-1.png)
![Import#2](https://github.com/cacti/plugin_mactrack/blob/develop/docs/images/mt_import_device-2.png)
![Import#3](https://github.com/cacti/plugin_mactrack/blob/develop/docs/images/mt_import_device-3.png)

And finally we can go to Device Tracking > Devices and see the current status

![Import#4](https://github.com/cacti/plugin_mactrack/blob/develop/docs/images/mt_import_device-4.png)

Since the poller hasn't run yet, we see our device as unknown and with all counters empty.

You can manually scan device types to match new devices as shown in [Rescan Device Types](https://github.com/cacti/plugin_mactrack/wiki/Rescan-Device-Types)

After the first run you should start seeing something

![Devices#1](https://github.com/cacti/plugin_mactrack/blob/develop/docs/images/mt_devices-1.png)

