# Automate the garden irrigation

I have divided my garden with 7 zone valves, all with gardena valves 24V AC and connected to 25 mm water distibution in 3 valve boxes.

[[/images/Beregnung.svg|Garden with 7 zones]]

They can be controlled by a gardena irrigation controller for 8 zones, that's a simple scheduler with a bad operation concept. The controller resides in my garage. I decided not to replace it, but to be able to switch between gardena and my raspberry pi and to replace the gardena transformer with an electronic one in a wall box.

On the DIN-rails in the wall box are the transformers from 230V AC to 24V AC and 230V AC to 5V DC, one fuse for the 230V AC, the Raspberry Pi 3 B+, one relays-board with 8 relays.

[[/images/wallbox_open_S.jpg|The open wallbox]]
[[/images/wallbox_closed_S.jpg|The closed wallbox with gardena controller]]

And this is the menu of the garden in Home Assistant:

[[/images/Oberflaeche1.png|each blue arrow can switch on or off the valve]]
[[/images/Oberflaeche2.png|here I can select the day and the duration]]

### The automation

I have three types of irrigation
* Beete - flower beds
* Rasen - lawn
* Hecke - hedge

The triggers for the automation are 
* 4 h before sunset for the lawn
* sunrise for the flower beds
* sundown for the hedge

The conditions are 
* day_of_week is selected in the array for the days where it should work
* AND next day it will not rain more than 5 mm

THEN script for the type will be started

The three scripts do this:
* start zone
* wait time in hh:mm set for the zone
* stop zone
* wait 1 minute
* start next zone
* wait time in hh:mm set for the next zone
* stop next zone
* wait 1 minute
* and so on

the logbook shows something like this:
[[/images/logbook.png|logbook with the flower beds]]