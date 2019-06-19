The electronic hardware was broken down into two parts: a power board and a sensor board. There are multiple reasons for this design choice stemming from our objectives set out in the introduction: small area and cost effectiveness. By distributing the electronics across the strap we have successfully avoided an increase in width making the bracelet more comfortable for the user. An alternative solution to this would have been using High Density Interconnect technology and multilayer boards but we have opted against this option as this would have increased costs by 40%[[1]](#hdi_cost). Furthermore the separation between power and sensor modules was chosen to minimise the number of wires going from one board to the other.


# Power Board

The power board was broken down into 3 parts: charging unit, energy harvesting unit and battery gauge. The charging unit takes care of charging the battery when the device is plugged into a USB power source. The energy harvesting unit provides a frontend to the Peltier module used for self charging as well as takes care of power regulation and charging the battery from the energy harvester. The battery gauge is used to keep track of the charge in the battery.

## Charging Unit

## Energy Harvesting Unit

## Battery Gauge


# Sensor Board


<a name="hdi_cost">1</a>: Based on quotes from [PCBWay](https://www.pcbway.com/)