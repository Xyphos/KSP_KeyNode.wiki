**KeyNode** for [Kerbal Space Program](http://kerbalspaceprogram.com) allows the player to manipulate Maneuver Nodes in Map View using the number pad on their keyboards, or create and execute Maneuver Nodes if [MechJeb](https://github.com/MuMech/MechJeb2) is also installed. (See below for [MechJeb](https://github.com/MuMech/MechJeb2) keys)  
> * The Vessel must be in flight, with the Map View displayed, and time can not be in a Time Warp, in order for this mod to work.  
> * [MechJeb](https://github.com/MuMech/MechJeb2) is _not_ required, but highly recommended.

***
The **RIGHT ALT**, **RIGHT CTRL** and **RIGHT SHIFT** keys are used to control the _DELTA_ AMOUNT;
* Holding _none_ of these keys will default _DELTA_ to **1 m/s**.
* Holding **RIGHT CTRL** will set _DELTA_ to **10 m/s**.
* Holding **RIGHT SHIFT** will set _DELTA_ to **100 m/s**.
* Holding _both_ **RIGHT CTRL** and **RIGHT SHIFT** will set _DELTA_ to **1000 m/s**.

***
However, the **RIGHT ALT** key is used for smaller adjustments;
* Holding **RIGHT ALT** will set _DELTA_ to **0.1 m/s**
* Holding **RIGHT ALT** and **RIGHT CTRL** will set _DELTA_ to **0.01 m/s**
* Holding **RIGHT ALT** and **RIGHT SHIFT** will set _DELTA_ to **0.001 m/s**
* Holding **RIGHT ALT**, **RIGHT CTRL** and **RIGHT SHIFT** will set _DELTA_ to **0.0001 m/s**

***
After _DELTA_ is set, you can use the following keys to alter your Maneuver Node:
* **NUMPAD 1** will _subtract_ **PROGRADE** by the _DELTA_ amount. (increases retrograde)
* **NUMPAD 2** will _subtract_ **NORMAL** by the _DELTA_ amount. (increase anti-normal)
* **NUMPAD 3** will _subtract_ **TIME** by the _DELTA_ amount, in seconds.
* **NUMPAD 4** will _subtract_ **RADIAL** by the _DELTA_ amount. (increase radial-in)
* **NUMPAD 5** _is reserved, see [MechJeb](https://github.com/MuMech/MechJeb2) Integration below_.
* **NUMPAD 6** will _add_ **RADIAL** by the _DELTA_ amount.
* **NUMPAD 7** will _add_ **PROGRADE** by the _DELTA_ amount.
* **NUMPAD 8** will _add_ **NORMAL** by the _DELTA_ amount.
* **NUMPAD 9** will _add_ **TIME** by the _DELTA_ amount, in seconds.

***
Additionally, there are keys that alter your Maneuver Node's **TIME** by whole orbital periods;  
These keys **DO NOT** use the _DELTA_ modifiers.
* **NUMPAD PLUS** will _add_ an **ORBIT** to your Maneuver Node's **TIME**.
* **NUMPAD MINUS** will _subtract_ an **ORBIT** from your Maneuver Node's **TIME**, if able;  
it'll never subtract past the current time.

***
The **KEYPAD MULTIPLY** (asterisk, star, etc) key will Time-Warp to **SOI Transition**, if possible.  
If your Vessel would eject from a Celestial Body or encounter another, this feature will Time-Warp to the **SOI Transition**.

***
The **BACKSPACE** key is used to delete nodes, _but **RIGHT SHIFT** is required as a safety precaution_;
* Holding **RIGHT SHIFT** and pressing **BACKSPACE** will delete the _LAST_ Maneuver Node created.
* Holding **RIGHT CTRL**, **RIGHT SHIFT** and pressing **BACKSPACE** will delete _ALL_ maneuver nodes.

***
# MechJeb Integration
As of v1.0, seamless [MechJeb](https://github.com/MuMech/MechJeb2) integration was added, so common maneuvers and/or operations can be performed without requiring [MechJeb](https://github.com/MuMech/MechJeb2)'s GUI to be visible or interacted with.
* **KEYPAD ENTER** will cause [MechJeb](https://github.com/MuMech/MechJeb2) to execute the _NEXT_ Maneuver Node.  
If **RIGHT SHIFT** is held down, [MechJeb](https://github.com/MuMech/MechJeb2) will execute _ALL_ Maneuver Nodes instead.  
--> If [MechJeb](https://github.com/MuMech/MechJeb2) is already executing a Maneuver Node and **KEYPAD ENTER** is pressed, [MechJeb](https://github.com/MuMech/MechJeb2) will abort the Maneuver Node's execution.


* **KEYPAD 0** will create a **CIRCULARIZATION** Maneuver Node.  
By default, The Maneuver Node will be placed at your current orbit's **APOAPSIS**, if possible.  
If your current orbit is hyperbolic, doesn't have an apoapsis, or if **RIGHT SHIFT** is held down, the Maneuver Node will be placed at your current orbit's **PERIAPSIS** instead.


* **KEYPAD PERIOD** will create a **MATCH TARGET VELOCITY** Maneuver Node.  
The Maneuver Node will be created at the closest approach distance to the target.  
This is useful for orbital rendezvous prior to docking.


* **KEYPAD 5** will create an **INTERCEPT COURSE CORRECTION** Maneuver Node.  
_NumLock **MUST** be turned on_!  
This is useful if your orbit doesn't intercept your target closely.


* **KEYPAD DIVIDE** (slash) will create a **TRANSFER** Maneuver Node.  
--> _Advanced Porkchop Transfers are not supported currently, but will be added in a future release_.  
By default, a **Hohmann Transfer** Maneuver Node will be created, if possible.  
--> _Your Vessel and Target must be in the same **Sphere of Influence**_ for Hohmann Transfer. 
* Holding **RIGHT SHIFT** and pressing **KEYPAD DIVIDE** will create a **RETURN FROM MOON** Maneuver Node, if possible.