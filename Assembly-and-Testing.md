# PCB Assembly
Due to the nature of the product there were strict size limitations for the PCBs, which made it necessary to use as small components as feasible. This of course increases the difficulty of assembly, hence the option for ordering assembled PCBs has been investigated. While the cost was low, unfortunately the lead time for [PCBWay](https://www.pcbway.com/) to source the components was too long and the service could not be utilised in this project. This meant that the boards had to be soldered in the lab.

The [stencil](https://github.com/ledangaravi/remote-patient-monitoring/tree/master/PCB/stencil) for applying the solder paste was laser cut from a 0.075 mm [mylar sheet](https://uk.rs-online.com/web/p/electrical-chemical-insulating-films/7850795/). This took a couple iterations to perfect and spending time on this was crucial since having the right amount of paste in the correct places saves a lot of trouble later on. A main issue was having too much solder paste, which caused shorts on the board. Due to the small component sizes and packages with pins on the bottom, this was difficult and time consuming to fix. Reducing the solder mask size for laser cutting has practical limitations due to the thickness of the cut as the laser burns away the material.

The key points when laser cutting the stencils:
* reduce the solder mask layer size to 80% compared to the pad size
* further reduce the large ground planes under the chips
* shrink small pitch pin pads from rectangles to lines
* use raster mode for larger, well spaced pads (resistors, capacitors,etc.) - burns the material away and does not leave small bump along the edges
* flip the image before cutting - ensures that the small bumps along the cuts are facing upwards when applying the paste
* laser cutter settings for [VLS3.50](https://www.ulsinc.com/products/platforms/vls3-50):
  * vector cut: 50% power, 100% speed
  * raster cut: 70% power, 70% speed

To ease the assembly process a [holding bracket](https://github.com/ledangaravi/remote-patient-monitoring/tree/master/PCB/bracket) was laser-cut to hold the boards in place while applying the paste. The bottom piece contains a cut-out for the components on the bottom side of the sensor board.

The board is then pasted and populated with the components and finally placed in the reflow oven. Preheat to 160°C for 3 minutes, increase to 247°C for 2 minutes and finally a slow 3 minute cool-down to 210°C. For the two sided sensor board, the side facing the skin is soldered first, with the exception of the large LEDs and photo diodes. These can not take the temperature and due to their size might fall of when the the board is flipped and the other side is being soldered in the oven. These components need to be hand soldered at the end.

# Testing