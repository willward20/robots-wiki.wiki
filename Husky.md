The information provided in this wiki page comes from the [Husky User Manual](https://docs.clearpathrobotics.com/docs/ros1noetic/robots/outdoor_robots/husky/user_manual_husky/), the [Quick Start Guide]() provided for our customized robot, user observations, and correspondence with Clearpath Support. 

# Batteries

The Husky is powered by two batteries:

1. SLA (Sealed Lead Acid) battery powers the MCU and the motor drivers
2. LiFePO4 (Lithium Iron Phosphate) battery powers the rest of the system (including the primary and secondary computers)

# Status Panel

On the rear of the Husky, there is a status panel that includes:
1. Battery Status (**It is unclear whether this is just the SLA or both batteries**)
2. Communication Status (COMM)
3. General Error Status: red means the Husky will not drive due to engaged E-STOP, low battery, or other error
4. Emergency Stop Status: red means that one of the E-STOP functions is engaged, preventing robot motion
5. Charge Indicator


# Emergency Stop System

The Husky's emergency stop systems allow the user to stop the motors and prevent the robot from moving. 

First, the silver lock on the rear of the Husky is used to engage "lockout" mode. When the key is inserted and turned to "lock", all robot motion is disabled. The motors will not move. To disengage lockout mode, simply turn the key to the "unlock" position. Note that when the robot is locked (and with the computers powered on), the COMM indicator on the status panel will turn yellow, and the emergency indicator will turn red, but the E-STOP indicator will not turn on. 

Second, there is a red E-STOP button located on the rear of the Husky. Pressing the button in so it clicks in place engages the E-STOP feature. If the robot was moving, pressing the button will halt the motors. To disengage this E-STOP button, twist it so the button releases (pops up). 

Finally, the Husky comes with a wireless E-STOP system. Inside the Husky is a receiver that engages emergency stop until it receives the disengage signal from the transmitter. Press the small black button next to the antenna of the transmitter to turn the device on. The red button on top has an LED that will light up when it is on. Similar to the E-STOP button on the rear of the Husky, the transmitter's E-STOP button is engaged when it is pressed in and disengaged when twisted to release. 

If any of these three emergency stop features are activated, the robot will not move.  When either of the red E-STOP buttons are engaged, the E-STOP indicator on the status panel will light up red. All E-STOP systems (the two buttons and the silver key) must be disengaged for the robot to move. 


# Boot-Up Procedure

First, open the SLA panel on the rear of the robot (press the two black buttons and pull the panel out) and ensure that the SLA battery is securely plugged into the MCU. Next, close the SLA panel and press the silver, circular switch on the rear of the Husky to power on the MCU and motor drivers. The button should light up blue, and the Husky's status panel should light up.

To power on the primary and secondary computers, turn the black knob on the rear of the husky from "OFF" to "ON". This connects the LiFePO4 battery to the rest of the system, including the computers. On each side of the Husky, the silver, circular switches should light up blue. Note that to turn on the computers, you do not need to press the silver switches before or after turning the black knob. They will turn on automatically when the knob is turned to "ON". Pressing the silver switches next to the primary and secondary computers AFTER they have been turned on will shut them off.



# Charging the Batteries

The SLA battery is located at the rear of the Husky behind a removable panel. Press the two two black buttons on the panel to open it. Inside, the SLA battery is plugged into the MCU. You can remove the SLA battery completely from the robot by unplugging it from the MCU and pulling it out by the foam handle. 

The SLA battery can be charged internally while it is plugged in to the MCU by connecting the charging cable to the external charge port and plugging the charger into a wall outlet. **(Unsure if this is safe, however).** The battery can also be charged after it is removed from the robot by plugging in the charging cable and plugging the charger into an outlet. 

The LiFePO4 battery, on the other hand, is embedded inside the robot itself. **NEED TO VERIFY ITS EXACT LOCATION!!** It also has an external charging port on the rear of the robot for charging the battery while it is inside the robot. **But this may be unsafe. It has not been tested yet.**
