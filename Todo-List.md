# Home Assistant

## New Stuff

+ CalDev using Synnology Calendar
  + Weekday bedtime calendar
  + Janet notification an hour before events with a location
    + If we're home and the destination is less than an hour away
+ Make sure all automations have entries on settings page
+ Last living room activity
  + track activity state, but not if off
+ Power script restores last activity when switching to on
+ Set up play/pause/etc on media page for listen to music activity
+ Use webhooks to report
  + Backups
  + Phone power state (via tasker)
+ Add alexa fallback intent to prompt for new command
  + Going to require appdaemon
+ Add hold action for volume buttons to change volume by 3
+ In bed Mode
    - input switch - add condition to all bedroom "home mode" automations (which turn things on) that prevents them from firing if on
    - A second automation will turn in bed mode off at midnight(?)
+ Automation that sends telegram message is disk status not normal
+ Condition card on climate tab that shows a highlighted alter when there are NWS alerts
+ Hide the media controls when Switch is active or when the system is off.
+ TorqueOBD2
+ Floorplan
+ tract rss feed display with media center
+ Dark Sky Weather Summaries on climate tab
+ ~~Convert media center button entity cards to use call-service instead of toggle~~
+ ~~Speech enhancement intent for sound bar~~
+ ~~Move Speech Enhancement button from the listen conditional card, to the audio button row~~
+ ~~Create sensor templates for activity id and device id~~
+ ~~Rework media buttons to not use scripts~~
+ ~~Durable backups~~
+ ~~Convert netatmo anemometer readings to imerial~~
+ ~~Add additional bedroom AC functions to interior climate~~
+ ~~Split template automations into functional groups to make editing easier~~
+ ~~Adjust away automations~~
+ ~~Fix button themes~~
+ ~~Display Unoccupied Mode on Settings Page~~
+ ~~Upgrade to 0.84~~
    - ~~Make sure button entity bug for chrome on touch screens is fixed~~
    - ~~Standardize lovelace per the changelog~~
+ ~~Add USGS sensor~~

## Documentation
+ HASS user creation (for sensors)
+ Automations

## Bugs
+ ~~watch_activity template sensor doesn't always update~~
+ ~~Janet's attempt to "switch to" from an off state results in a timeout due to how long it takes the TV to respond to IR (14 seconds).~~

# Work Tab
+ Move heater input
+ Add drive time - both directions
+ Use Sonoff to detect heater state and flip binary sensor automatically via webhook
+ Exterior facing IP cam(s)
    - Also on Camera Tab

# Hardware
+ Set up on/off switch for record player transmitter
+ Upgrade to RPi 3B+
+ Use my hacked sonoff for something

# Good Janet (a.k.a. [AppDaemon](https://www.home-assistant.io/docs/ecosystem/appdaemon/))
+ Intents:
  + Weather In
  + Drive Time To
+ Respond to input from Telegram
+ Combine current template sensors using attributes
+ Interactive bedroom ac intent for Janet
+ Improve NWS alert cool down so I don't miss worsening conditions.

# Seasonal Themes
+ Jan: Clean White
+ Feb: Cold
+ Mar: Warming into greens
+ Apr: Warm blues for showers
+ May: Bright an floral
+ Jun: Lush organic
+ Jul -- Sept: Yellows and browns
+ Oct: Orange and Black
+ Nov: Orange and Brown
+ Dec: Red and Green
