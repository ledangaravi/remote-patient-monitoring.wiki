# Basic challenges of the wearable industry <br/>
One of the most challenging aspect of the wearable industry is the design. A wearable needs to be small, narrow, adjustable and as light as possible.<br/>
The wearable also needs to be non-invasive.<br/>
-	Small: <br/>
The wearable needs to be part of the body, like an add-on that doesn’t affect your everyday life. For this, a small device is necessary. If too big, the wearable may impede classic movement such as putting a shirt.<br/><br/>
-	Light: <br/>
A very important aspect in a wearable is the weight. An excessive weight may affect everyday movement and may tire the wearer. In addition, the wearable location is the extremity of the arm (for a wristband), so the torque needed to move the mass is larger than anywhere else on the arm.<br/><br/>
-	Adjustable: <br/>
Every wrist is different in terms of dimensions. Some wrists are extremely wide and some very narrow, in addition of that, the diameter of the wrist is very variable. The adjustable aspect of the wristband is therefore a key challenge. The adjustable aspect will be more detailed below.<br/><br/>

# Design considerations for the project, components requirements  
To begin, the wristband is mostly for elderly people, this group is known to have difficulties with complicated technologies so the object needs to be simple to put and simple to use.   
The wearable is located on the wrist, it is a wristband.  
The two main constraints of the design are the components that need to have direct contact with the skin: the Peltier module, the blood oxygen sensor and the green light PPG sensor. The other constraint is the location of the components. The two sensors (blood oxygen and PPG sensors) are located on the Sensor Board. They need to be located on the lower part of the wrist. The Peltier module is connected to the Power board and needs to have one side completely in contact with the skin to allow an important heat transfer.  
The other important component that needs to be taken in account is the NFC tag, it needs enough space not to be strongly folded at any point. There is also wires that join the two boards.  
The USB-C needs to be accessible to allow charging.  
  
The dimensions of the parts are depicted in the table below:  

| Module name           | Width(mm) | Height(mm) | Depth(mm) |
| --------------------- | --------- | ---------- | --------- |
|Sensor PCB             |     20    |     40     |     4     |
|Power PCB              |     20    |     30     |     2     |
|Battery                |     20    |     26     |    3.8    |
|Peltier                |     15    |     15     |    3.8    |
|Heat Sink for Peliter  |     15    |	  15     |    2.5    |

# Design History

**Design 1**<br/><br/>
The first idea and concept was to use 2-part silicone and make a wristband in silicone. The material was mainly chosen because of its flexibility. However, a 2-part silicone is usually used as follows to create mould: <br/>
1-	3D design an object to copy<br/>
2-	Print the object and place it in a box<br/>
3-	Pour the 2 part silicone in the box and let rest<br/>
4-	After the specified time, remove the 3D printed object to obtain a mould in silicone<br/>
5-	Finally, pour resin into the mould and you can duplicate the object as many time as you want<br/>  
The design idea was different from the classic process described above, the final product is made of silicone and the mould is 3D printed. The process is more simple and is as follows:<br/>
1-	3D design a 2 part mould<br/>
2-	Print the mould<br/>
3-	Pour the 2 part silicone into the mould <br/>
4-	After the specified time, remove the silicone<br/>  

The silicone used was PlastiGel 25. This silicone was chosen because of its quite fast demould time, only one hour and a relatively long pour time of five minutes. The additional criterion was the simplicity of the ratio mix, this silicone is 1A:1B meaning that the same amount of part A and part B needs to be mixed to create the final silicone.  
The silicon is depicted in the following image:  
<img src="https://rpmsupplies.com/wp-content/uploads/2018/02/PLATSIL-25.jpg" alt="First design" width="500" />

The first design was created at a very early stage and is a very idyllic design as it was made before knowing the PCB dimensions. It is more a concept. The mould is just a strap adjustable using small notches and contains a space for the PCB.<br/>
The two part mould is as follows:  

Part 1: the main "container"  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/Mold1View.PNG" alt="First design" width="450" />
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/Mold1ViewZoomed.PNG" alt="First design" width="450" />  

Part 2: the lid  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould1lid.PNG" alt="First design" width="450" />
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould1lid2.PNG" alt="First design" width="450" />  

The two parts can be assembled this way:  

<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould1together.PNG" alt="First design" width="450" />
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould1togetherBottom.PNG" alt="First design" width="450" />  

This design was obviously rejected and updated to a next version because there were not enough space for the PCBs, NFC tag and USB-C connector. <br/>
The notches design was abandoned for its lack of adjustability and was replaced by Velcro to ensure a complete and reliable contact between the skin and the components cited above. In addition it ensures that the wristband don't fall.  

**Design 2**  
The mould idea was kept and the components were added to the mould to have an idea of the space needed for each component and the placement. As said before, the notches were deleted and replaced by space to glue the Velcro.  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould2-2.PNG" alt="First design" width="450" />
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould2.PNG" alt="First design" width="450" />  

This design has the advantage to be very narrow with only 25mm width. But the main issue was about the length as explained below.  
 
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould2dimensions.PNG" alt="First design" width="450" />

Indeed, PCBs, Battery and Peltier module are not flexible and therefore will be straight. The wrist is curved and can be seen as an ellipsoid but with a deeper look, it is more a mixture between a parallelepiped and an ellipsoid the two opposite length have the same size and are straight whereas the other two opposites sides are curved. So, only the two length can accommodate components since they are curved like a parallelepiped with 2 curved sides. This concept is illustrated in the image below.  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/wirst2.jpg" alt="First design" width="450" />  

The flat part of the wrist (length A) is around 50mm, and by this consideration it was realised that a narrow design implies two very long sides that are greater than 50mm. The images below illustrated the measurement of the two "flat" sides.  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould2pelandpow.PNG" alt="First design" width="450" />  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould2sens%20and%20batt.PNG" alt="First design" width="450" />  

The Peltier module and the Power PCB side by side is around 73mm long which is way more than te 50mm measured on the people writs, same for the sensor PCB and battery with a length of 80mm.  
  
The wristband needs to be made wider to reduce the length on both sides. Also, the silicone surrounding each component was so thin that by curving it (while wearing), it would have broken and the components would have slide outside of the wristband. In addition to that, the distance between the power PCB and the battery was too much and needed to be reduced. Finally, the design didn’t take care of the Bluetooth antenna on the sensor PCB and the NFC tag.

**Design 3**  
The third design is quite similar to the second one expect that the sensor board was flipped and the battery and Peltier module are next to each other, both close to the Power PCB.  
The mould is as follows: (the lid is simply a plate and is not included for brevity purposes)
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould3.PNG" alt="Third design" width="450" />  

This mould was 3D printed and the first silicone pouring was tried to realize the first prototype and appreciate the feeling of the silicone on the skin.  

The videos and pictures bellow illustrate the process.  
Mixing the two-part silicone:  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mixingsilicone.gif" alt="First design" width="450" />  
After pouring the silicone into the mould, the mould is closed and after more than one hour, the mould can be open and the silicone is ready.  
Holding the mould:  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/holdingmould3.png" alt="First design" width="300" />  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/holdingmould3-2.png" alt="First design" width="300" />  

Taking out the silicone:  

<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/openingsilicone.gif" alt="First design" width="450" />  

 
The object was as expected and the mould process worked well. The main issue was that the silicone was quite heavy, this weight was due to the thickness of the wristband based on the PCBs dimensions with components. Also, it was noticed that when wrapping around the wrist, the silicone was cleaving on the narrow parts as predicted from the Design 2. The design felt quite bulky and in addition of that the contact with the skin was uncomfortable and the silicone was a bit sticky. It was decided to reduce significantly the area of contact between the skin and the silicone by introducing a new material: elastic fabric.  

**Design 4**  
The silicone part was split in two, one for the sensor board, and one for the power board, Peltier module and the battery. 
The following images illustrate the moulds and the holding of the mould poured with silicone.  

Power module mould: includes power PCB, Peltier module and battery.  

<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould4power.PNG" alt="First design" width="450" />  

Sensor module mould: includes sensor PCB.  

<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould4sensor.PNG" alt="First design" width="450" />

This design was printed and pour with silicone. The result was good, however, when trying to link the two modules together, the silicone couldn’t tolerate such a pression on the sides and broke. Therefore, this design was abandoned, and the silicone material was definitely abandoned due to its extreme flexibility that leads to a certain fragility and the sticky feeling on the skin.   


**Design 5**  
The 2 modules idea linked together by elastic fabric was kept and the modules were now 3D printed using PLA (polyactic acid), an alternative to pollutant plastic that can be made from corn, cassava, sugarcane …  

The sensor module was designed and printed as below:  

<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould5sensor.PNG" alt="sensor design" width="450" />  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould5sensor2.PNG" alt="sensor design2" width="450" />  

The sensor module is almost a square with two lateral holes to link using the elastic fabric. It also doesn’t have any covering on the skin direction to let the sensor be in direct contact with the skin.  


The power Module:  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould5power.PNG" alt="sensor design2" width="450" />  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould5power2.PNG" alt="sensor design2" width="450" />  

The power module is split in two stages. The disposition is clear in the following sliced image:  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould5powerSLICED.PNG" alt="sensor design2" width="450" />   

On the right, the Peltier module is held by very tiny tips on both sides. The grid on top allows a good air flow from the heat sink to the outside. On the left, there is two stages, the lower one is for the battery and the top one is for the Power PCB and has some space on the side to allow the USB-C charger.
This design was a very great progress in terms of dimensions. However, the tip that was holding the Peltier modules were too small and can’t be printed. Increase the width of those tips would have let a space between the skin and the Peltier module too important to conduct a significant amount of heat. And the grid on top was believed to be too big and without enough exposition to the air for the heat sink. Also, the separation between the two stages was printed with support and almost impossible to remove. Some spaces for the wires of the battery and Peltier were missing so needs to be added.  
 
**Design 6**  
The sixth design has some new features:
Spaces for the wires to go from the power to the sensor PCB, and space the battery and Peltier to connect to the power PCB. The separation between the two stages was replaced by small tips on the corners to hold the PCB. By adding space for the wires connecting the two PCBs, the hole for the fabric were cut in two. The Peltier module is sliding into the part and hold in place thanks to the pressure from the sides of the part on the heatsink. The heatsink in completely exposed to the air expect for 3 sides.  

The power module:  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould6power.PNG" alt="pow" width="450" />  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould6power2.PNG" alt="sensor design2" width="450" /> 

The sensor module:  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould6sensor.PNG" alt="sensor design2" width="450" />  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/mould6sensor2.PNG" alt="sensor design2" width="450" /> 

This design was kept as the final design. It is very light, thin and particularly comfortable. 

The drawings are available below:  
The Power module:  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/powPCB%2BpeletierbattVersion5flat.PNG" alt="sensor design2" width="800" />  
The Sensor module:  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/SENSORMODULEP24.PNG" alt="sensor design2" width="800" /> 

**Sewing the strap and final product**  
The strap was sewed to the two modules. One side of the strap has a lining to integrate the NFC tag and the wires that goes from one module to the other. The other side is an adjustable velcro that allows to fit all the wrists. The fabric covers the entire sensor module.  
The velcro was sewed to the fabric and then the fabric to the module. The video below shows the sewing of the velcro on the fabric.  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/sewing.gif" alt="First design" width="450" />  
The final wristband without the PCB is in the figure below:  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/readywristband.png" alt="First design" width="600" />  

After adding the PCBs, Peltier module with heatsink, the battery and linked the two boards, the final design looked like that:  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/whitestrap.png" alt="First design" width="400" />   
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/blackstrap.png" alt="First design" width="400" />  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/whiteandblackstrap.png" alt="First design" width="600" />  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/wiki/strap%20design/show.gif" alt="First design" width="600" />
 

The final design meets all the requirements previously stated. It is light, narrow, adjustable to all wrists and the components are in direct contact with the skin where they needed to be.  
