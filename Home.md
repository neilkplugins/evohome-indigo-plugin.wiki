# Welcome to the evohome-indigo-plugin wiki!

For European Evohome users this plugin has the same functionality as the former plugin, but the menus are simplified as it only supports Evohome.

## Installation

The configuration options are simple, just add your username and password, please check it works correctly first by logging in 

https://international.mytotalconnectcomfort.com/Account/Login 

As this will prove the credentials are valid.

## Creating Devices

From the plugin menu you can run "Log Evohome Device ID's" and details of your location including the zones will be writing to the event log.  This will prove the plugin is communicating with the TotalComfortConnect service.

If this is successful then go ahead and from the plugin menu run "Create Evohome Devices" which will add a device per heating zone, Domestic Hot Water if you have it, the Evohome Controller itself and a device representing your location.  Currently this has only been tested with a single location.

## Actions

The devices should be created, with a thermostat for each zone.  When applicable (as it is heat only and no fan speeds) the generic thermostat actions work, as well as Evohome specific actions that support the custom Evohome modes.

These actions should be pretty clear and correspond to the options and actions available in the Evohome app.

