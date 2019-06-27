**Design considerations for the project, components requirements**  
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
