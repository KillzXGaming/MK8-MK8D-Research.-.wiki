Edit with [bin editor here](https://gitlab.com/Syroot/NintenTools.MarioKart8/-/tags/bin_editor_2.1.0).

A note. Rows are usually parts. Determining which part is which, it is in the same order as performance.bin parts. 

### -- DTOM --
 //Driver related??

### -- BODY --
 Kart body params
 
### --- TIRE --
Note. All values generally will affect all karts and or bikes depending on the setting

| Section| Value |
| --- | --- | 
| A | Unknown | 
| B | Height //Moves the kart position up/down like monster wheels do. |
| C | Rotation in radians. Tilts the kart a bit | 
| D | Offsets the wheels from karts (not bikes) by side |
| E | Unknown |
| F | Offsets the wheels from karts (not bikes) by height. |
| G | Similar affect from F. Uncertain what is different. Possibly uses both to detmerine the right position |
| H | Unknown. Set to 1 for all tires. |



### --- WING --
Glider params
 
### --- BDDR --
How drivers effect kart bodies.  Each column is a body, each row a driver
 
### --- WDDR --
How drivers effect gliders. Each column is a glider, each row a driver

### --- BDTR --
How the kart body effects tires . Each column is a body, each row a tire

| Section| Value |
| --- | --- | 
| A | Scale X | 
| B | Scale Y | 
| C | Unknown | 

### --- BDWG --
How kart bodies effect gliders.  Each column is a body, each row a glider

### --- TRBD --
How tires effect bodies.  Each column is a tire, each row a kart body.

### --- TIRP --
The axle to assign to (0 - 20) to assign to the tire. Forms the position of the tires

### --- DREF --
Driver effects?

### --- TREF --
Tire effects?

### --- BDEF --
Kart effects?
