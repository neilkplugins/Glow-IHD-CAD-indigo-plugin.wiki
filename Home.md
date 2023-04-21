# Welcome to the Glow IHD/CAD Indigo Plugin wiki!

## Introduction & Background

![Glow IHD / CAD](https://user-images.githubusercontent.com/12731595/82801404-278aee00-9e75-11ea-9915-ca4fc05f156a.png)

The first step is to check if your meter is compatible with the service which you can do at www.glowmarkt.com this first version of the plugin does require you to use the MQTT service and for realtime data and is currently only tested against the combined Glow IHD/CAD shown above (but should work with the Glowstick that supports older SMETS1 Meters).  The latest version does also use the recently added functionality to the API which can ask for a "catchup" reading from your electricity meter without needing the hardware, just a free account from the bright app.  This will not give you real time data, but it will get the usage from the most recent complete 30 minute period (previously you could only get this data from the day before).

You can then order the Glow IHD/CAD which following a slick registration and ID validation process, sharing the details of your smart meter that allow Hildebrand to pre-configure it for your meter.  Once it arrives you simply need to connect it to your home WIFI, and in time it syncs with your meter.  You can then test functionality either on the display itself, or via the excellent Bright app.

During the registration process you will be asked if you wish to add API access and also consume the MQTT service.  Once the data was flowing to the APP and it had synced with my meter, I was able to request MQTT details and access to the service.

Once you have this you can setup the plugin.

## Configuring the Plugin if you have a GlowStick or IHD/CAD (highly recommended)

The first step in this process is actually to download flyingdivers MQTT Connector plugin http://www.indigodomo.com/pluginstore/211/ 

This does the heavy lifting of connecting to Hildebrands MQTT service.

First create a Glowmarkt MQTT Broker device, with the model "MQTT Broker"

![Device Creation dialogue for MQTT broker](https://user-images.githubusercontent.com/12731595/82802609-13e08700-9e77-11ea-8e36-142294b32c0e.png)

Then in the device configuration page, first select the "Connection Info" section and enter the information as follows

![Connection Info Section](https://user-images.githubusercontent.com/12731595/82802911-95381980-9e77-11ea-800e-2725466bf2fb.png)

Then move to the topic subscriptions section and then subscribe to the topic associated with your device using the hardware identifier (it is in the MQTT details you will be supplied, or in the devices section of the bright app.  It is a long HEX number obscured below).

![Topic Subscriptions Section](https://user-images.githubusercontent.com/12731595/82803736-f4e2f480-9e78-11ea-87cd-55a4bdc70e1a.png)

If successful the Indigo device should show a green status indicator, and have the status "Connected 0", the "last_payload" device state should have the MQTT JSON Payload from your smart meter, and it should update every few seconds.

## Configuring a Message Trigger

The MQTT Connector plugin can also create a trigger when a new message arrives, and this mechanism is used to pass the message to the plugin.  Setup as shown below.

![Trigger Configuration](https://user-images.githubusercontent.com/12731595/82804192-c3b6f400-9e79-11ea-8c10-9515942c5147.png)

Then in the trigger actions define the following

![Trigger Action Config](https://user-images.githubusercontent.com/12731595/82804329-ff51be00-9e79-11ea-9f93-c133913c4817.png)

Where the Device is the broker device you created earlier.

And the last step is to define the message type (This is the name the MQTT connector uses to tag the message)

![Configure Queue Last Message](https://user-images.githubusercontent.com/12731595/82804470-4770e080-9e7a-11ea-8cbc-53e857f1e1da.png)

Note: When this is running you may wish to tick the "Hide trigger executions in Event Log" box so your event log is not flooded with messages.

## Configuring the Glowmarkt Plugin

You can now move onto to configuring the plugin itself.

![Plugin Config](https://user-images.githubusercontent.com/12731595/83940395-c7346e80-a7db-11ea-982c-9307cb0044a6.png)

If you initially just want to use MQTT, then you will need to select the checkbox in the dialog above (this allows people without the hardware to use the plugin)

 Now we need to  create a device.  In the device configuration you select the MQTT broker you created earlier.  If you also have the Octopus Energy Plugin and a Tariff device defined then you can tick the checkbox to associate it to your smart meter.  Again select the relevant tariff device and the actual costs will be dynamically calculated (a notional cost per hour based on the current rate and the instaneous energy usage).  It is notional as the rate does change every 30 minutes, but I feel the cost per hour is a reasonable baseline to compare running costs at a given point in time.

![Smart Meter Config](https://user-images.githubusercontent.com/12731595/82805132-6623a700-9e7b-11ea-99d6-6f1ef4d841a5.png)

## Configuring the Plugin for API Access (for historical data and if you do not have any hardware to access local data)

![Plugin Config](https://user-images.githubusercontent.com/12731595/84432917-69fa4c00-ac25-11ea-851b-e0d0b176649f.png)

You will need to add you credentials that you used earlier, and that you use within the bright app.  As the configuration is saved it will check the validity of your credentials, and at that point cache which meter resources are available (as well as storing an API authentication token).  Important Note, if you change the password on your Glowmarkt/Bright account you will need to update it in both the MQTT plugin and here.

You can leave the Polling Frequency in Minutes to the default of 10, but this will change the refresh frequency of API generated devices. This should not be set lower than 5 minutes (I will add validation for this).

NOTE: I need to update the images, but I have added an option to show the device state in £ or pence depending on your preference.  The device states themselves are always in pence, but the UI can show £ if you prefer.

If the dialogue saves, then you have successfully authenticated.

## Creating a Consumption Device.

The Data supplied for each meter type (gas or electricity) is delivered in either kWh or pence.  If you inform Hildebrand support that you are on the Agile tariff they will supply the costs at the actual variable rate through the API, so the costs can reconcile directly to your bill (rather than the fixed rate that the meter knows).

When you create a "Glowmarkt Daily Consumption" device, you will be asked to select the resource type, which will be a choice of Gas or Electricity, and consumption or cost.  If you have electricity and gas smart meters that would give you four choices, or only two if you just have electricity.

![device config](https://user-images.githubusercontent.com/12731595/83940988-acfc8f80-a7df-11ea-80be-b7c3a8479735.png) 

You then configure the device to update either with todays rates (which will populate and update throughout the day) or for Yesterdays Rates, which will as the name suggest pull the historical data for the full previous day.  The devices will refresh based on the frequency defined in the plugin configuration, default 10 mins.  This will update the current 30 minute period as well, so you will see the usage in the current period increase at each refresh (presuming you are consuming energy) until the 30 min period has completed, when the value will be fixed.



## Using the plugin

![states and devices](https://user-images.githubusercontent.com/12731595/84432481-c27d1980-ac24-11ea-94fa-b5c7f45b5393.png)

You can trigger on any of the device states shown above

![Plugin Triggers](https://user-images.githubusercontent.com/12731595/82805518-0ed20680-9e7c-11ea-82ed-71701ad6f46f.png)

for example, if your current consumption exceeds 5kW, send a pushover notification to the family !

![Annoy the kids](https://user-images.githubusercontent.com/12731595/82805850-9d468800-9e7c-11ea-9994-6557c7e5492d.png)


## Configuring with the new Local MQTT capability

First of all you will need to configure the CAD/IHD or your glowstick to your preferred local broker.  I use mosquitto running on a Pi (which also runs the Zigbee2MQTT) but you could run one on your Indigo server or use the MQTT broker plugin.

On the IHD/CAD you add the broker details via the settings menu ( Metering - MQTT )

I would then check that all is working using a tool like MQTT Explorer, when you should see something like 

![MQTT explorer showing glow messages](https://user-images.githubusercontent.com/12731595/233683358-4864ca51-7626-4a52-9fd9-3874c7deca5b.png)

You can then configure the MQTT Connector plugin to subscribe to the Glow Message, first of all create a MQTT Connector device of the model "MQTT Broker", then in the "Connection Info" section of the device configuration enter the details for the broker your IHD/CAD is connected to.

You can then setup the topic subscriptions as detailed below

![MQTT Broker Plugin Configuration by topic](https://user-images.githubusercontent.com/12731595/233681880-f47206fd-7564-45f9-b6c5-5aab5bc79f66.png)

Now create a trigger configured as shown in the image

![Trigger config](https://user-images.githubusercontent.com/12731595/233687057-78576241-2542-4a71-b6b4-f030544c11bd.png)

And then in the event settings configure it as shown, using the name of the Broker Plugin device you created in the earlier step, and taking care to match the message type field exactly as shown including case.

![Topic matches](https://user-images.githubusercontent.com/12731595/233686036-577255a0-d84c-43f4-b267-1dd25117f471.png)

Finally you can create the smart meter device by creating "Glowmarkt Smart Meter MQTT Local" device and selecting the name of the broker plugin device. 

![Smart meter device](https://user-images.githubusercontent.com/12731595/233686685-604a3ce2-d226-4aac-87c6-aa6b1dce3454.png)

This should now give you the live data.






 



