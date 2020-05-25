# Welcome to the Glow IHD/CAD Indigo Plugin wiki!

## Introduction & Background

![Glow IHD / CAD](https://user-images.githubusercontent.com/12731595/82801404-278aee00-9e75-11ea-9915-ca4fc05f156a.png)

The first step is to check if your meter is compatible with the service which you can do at www.glowmarkt.com this first version of the plugin does require you to use the MQTT service and for realtime data and is currently only tested against the combined Glow IHD/CAD shown above (but should work with the Glowstick that supports older SMETS1 Meters).  _Future versions will also access the API but this is limited to information that is available in the DCC (the smart meter shared infrastructure that all UK smart meters should now connect to)._

You can then order the Glow IHD/CAD which following a slick registration and ID validation process, sharing the details of your smart meter that allow Hildebrand to pre-configure it for your meter.  Once it arrives you simply need to connect it to your home WIFI, and in time it syncs with your meter.  You can then test functionality either on the display itself, or via the excellent Bright app.

During the registration process you will be asked if you wish to add API access and also consume the MQTT service.  Once the data was flowing to the APP and it had synced with my meter, I was able to request MQTT details and access to the service.

Once you have this you can setup the plugin.

## Configuring the Plugin

The first step in this process is actually to download flyingdivers MQTT Connector plugin http://www.indigodomo.com/pluginstore/211/ 

This does the heavy lifting of connecting to Hildebrands MQTT service.

First create a Glowmarkt MQTT Broker device, with the model "MQTT Broker"

![Device Creation dialogue for MQTT broker](https://user-images.githubusercontent.com/12731595/82802609-13e08700-9e77-11ea-8e36-142294b32c0e.png)

Then in the device configuration page, first select the "Connection Info" section and enter the information as follows





 



