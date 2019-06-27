**NEED TO ADD ALL PICTURES, RE READ BCZ ENGLISH SO BAD PROBABLY AND DO FORMATTING**  
**+ ADD SOME BULLSHIT ABOUT THE VELCRO ADJUSTABLE AND PUT SOME PICTURES OF FINAL REAL DESIGN WITH PCBS INSIDE AND ASK DANIEL FOR NICE PIC OF 3D (LEAFLET ONE IS ENOUGH ? ) **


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
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Strap%20Design/Mold1View.PNG" alt="First design" width="450" />
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Strap%20Design/Mold1ViewZoomed.PNG" alt="First design" width="450" />  

Part 2: the lid  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Strap%20Design/mould1lid.PNG" alt="First design" width="450" />
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Strap%20Design/mould1lid2.PNG" alt="First design" width="450" />  

The two parts can be assembled this way:  

<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Strap%20Design/mould1together.PNG" alt="First design" width="450" />
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Strap%20Design/mould1togetherBottom.PNG" alt="First design" width="450" />  

This design was obviously rejected and updated to a next version because there were not enough space for the PCBs, NFC tag and USB-C connector. <br/>
The notches design was abandoned for its lack of adjustability and was replaced by Velcro to ensure a complete and reliable contact between the skin and the components cited above. In addition it ensures that the wristband don't fall.  

**Design 2**  
The mould idea was kept and the components were added to the mould to have an idea of the space needed for each component and the placement. As said before, the notches were deleted and replaced by space to glue the Velcro.  
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Strap%20Design/mould2-2.PNG" alt="First design" width="450" />
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Strap%20Design/mould2.PNG" alt="First design" height="450" />  

This design has the advantage to be very narrow with only 25mm width. But the main issues were about the length. 
<img src="https://github.com/ledangaravi/remote-patient-monitoring/blob/master/Strap%20Design/mould2dimensions.PNG" alt="First design" width="450" />


Indeed, PCB, Battery and Peltier module are not flexible and therefore will be straight. The wrist can be seen as an ellipsoid but with a deeper look, it can be seen as a mix between a parallelepiped and an ellipsoid the two opposite length have the same size and straight and the other two opposites are curved. So, only the two length can accommodate components since they are curved like a parallelepiped with 2 curved sides. 
The flat part of the wrist (length A) is around 50mm, and by this consideration we realised that a narrow design imply two very long sides of the wristband (top and bottom) and that the two of them are largely greater than 50mm. The wristband needs to be made wider to reduce the length on both sides. Also, the silicone surrounding each component was so thin that by curving it (while wearing), it would have broken and the components would have slide outside of the wristband. In addition to that, the distance between the power PCB and the battery was too much and needed to be reduced. Finally, the design didn’t take care of the Bluetooth antenna.

**Design 3**  
The third design is quite similar to the second one expect that the sensor board was flipped and the battery and Peltier module are next to each other, both close to the Power PCB.  
PHOTO MOULD3
This mould was 3D printed and the first silicone pouring was tried to realize the first prototype and appreciate the feeling of the silicone on the skin.  
The 2-part silicone are 1A:1B mix ratio, meaning that it needs the same amount of both parts and has a 5 minutes pour time and 1 hour demould time.  
The videos and pictures bellow illustrate the process.  
FILE, FILE1, IMG3428MOV  
The object was as expected and the mould process worked well. The main issue was that the silicone was quite heavy, this weight was due to the thickness of the wristband based on the PCBs dimensions with components. Also, it was constated that when wrapping around the wrist, the silicone was cleaving on the narrow parts as expected from the Design 2. The design felt quite bulky and in addition of that the contact with the skin was uncomfortable and the silicone was a bit sticky. It was decided to reduce significantly the area of contact between the skin and the silicone by introducing a new material: elastic fabric.  
**Design 4**  
The silicone part was split in two, one for the sensor board, and one for the power board, Peltier module and the battery.  
MOULD4, mould4tenir
This design was printed and pour with silicone. The result was good, however, when trying to link the two modules together, the silicone couldn’t tolerate such a pression on the sides and broke. Therefore, this design was abandoned, and the silicone material was abandoned due to its extreme flexibility that leads to a certain fragility and the sticky feeling on the skin.   
**Design 5**  
The 2 modules idea linked together by elastic fabric was kept and the modules were now 3D printed using PLA (polyactic acid), an alternative to pollutive plastic that can be made from corn, cassava, sugarcane …
The sensor module:   
MOULD5SENSOR
The sensor module is almost a square with two lateral holes to link using the elastic fabric. It also doesn’t have any covering on the skin direction to let the sensor be in direct contact with the skin
The power Module  
MOULD5POWER
The power module is split in two stages. The disposition is clear in the following image:  
MOULD5POWERSLICED
On the right, the Peltier module is held by very tiny tips on both sides. The grid on top allows a good air flow from the heat sink to the outside. On the left, there is two stages, the lower one is for the battery and the top one is for the Power PCB and has some space on the side to allow the USB-C charger.
This design was a very great progress in terms of dimensions. However, the tip that was holding the Peltier modules were too small and can’t be printed. Increase the width of those tips would have let a space between the skin and the Peltier module too important to conduct a significant amount of heat. And the grid on top was believed to be too big and without enough exposition to the air for the heat sink. Also, the separation between the two stages was printed with support and almost impossible to remove. Some spaces for the wires of the battery and Peltier were missing so needs to be added.  
**Design 6**  
The sixth design has some new features:
Spaces for the wires to go from the power to the sensor PCB, and space the battery and Peltier to connect to the power PCB. The separation between the two stages was replaced by small tips on the corners to hold the PCB. By adding space for the wires connecting the two PCBs, the hole for the fabric were cut in two. The Peltier module is sliding into the part and hold in place thanks to the pressure from the sides of the part on the heatsink. The heatsink in completely exposed to the air expect for 3 sides. 
  

This design was kept as the final design. It is very light, thin and particularly comfortable. 
