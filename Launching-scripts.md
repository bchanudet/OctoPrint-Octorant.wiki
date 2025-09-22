> [!CAUTION]
> **NOW REMOVED**
>
> Script support has been completed removed in v1.4.0. Octoprint offers a much more powerful option with the [Event Manager](https://docs.octoprint.org/en/master/events/index.html). Two new events are available: `plugin_octorant_before_notify` and `plugin_octorant_after_notify`. An `{event}` variable is available to know which event was triggered by OctoRant.

> [!WARNING]
> **Depreciation notice** 
> 
> As of v1.3.0+, those settings are now deprecated and will be removed in a further release of the plugin.

OctoRant lets you configure external scripts to be executed before and after a message is sent to your Discord channel. Let's see how!

## Enable the flag in the configuration file.

First for the settings to appear in the control panel of OctoPrint, you have to manually add a value in your configuration file.

### Find the file

To find where your configuration file is stored on your computer, please follow the indications on [this page](http://docs.octoprint.org/en/master/configuration/config_yaml.html).

### Find the section about octorant

You will find it under the `plugins` section

```yaml
[...]
plugins:
  announcements:
    [...]
  octorant:
    events:
      printer_state_error:
        with_snapshot: true
      [...]
    url: http://discordapp.com/url/to/webhook
    username: My3dPrinter
[...]
```

### Add the flag

Right under `octorant:`, add the configuration value `allow_scripts: true`

```yaml
[...]
plugins:
  announcements:
    [...]
  octorant:
    allow_scripts: true
    events:
      printer_state_error:
        with_snapshot: true
      [...]
    url: http://discordapp.com/url/to/webhook
    username: My3dPrinter
[...]
```

### Restart OctoPrint.

The flag will only be considered once you restart OctoPrint. 

## Add your scripts to OctoRant's settings

Scroll to the bottom of the plugin's settings. You'll see two new fields allowing you to enter the scripts to be launched after and before a message is sent. 

Some considerations to take:
- Enter the complete path of the scripts, unless you have a good reason not to. 
- You cannot add arguments to the script.
- The user running octoprint must be able to run these scripts
- (On Windows) If file is not an `.exe, .bat`, please ensure the default program is set.
- (On linux) The file should have the executable flag and appropriate shebang if necessary

## Check that your scripts are correctly launched.

You can see the launch in `octoprint.log` and the output too, for example: 

```log
[...]
2018-06-09 23:01:14,259 - octoprint.plugins.octorant - INFO - startup:before File to start: '/home/debian/scripts/before.py'
2018-06-09 23:01:14,260 - octoprint.plugins.octorant - INFO - startup:before > Output: 'led ON'
```
