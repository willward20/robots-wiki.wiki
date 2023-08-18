# Quick Links
* [Husky User Manual (ROS 1)](https://docs.clearpathrobotics.com/docs/ros1noetic/robots/outdoor_robots/husky/user_manual_husky/) (much of Husky hardware/software info in this page come from this manual)
* [Husky Quick Start Guide]() (provided by Clearpath for our customized robot)
* [LiFePO4 battery data sheet](https://www.relionbattery.com/products/lithium/insight-gc2-24v)
* [LiFePO4 charger manual](https://8002792.fs1.hubspotusercontent-na1.net/hubfs/8002792/Manuals/Delta-Q_Technologies_IC-Series_Manual_710-0254Rev1.pdf)
* [LiFePO4 error support](https://support.delta-q.com/hc/en-us/articles/360044018472-IC-RC-ICL-Series-Faults-and-Error-Codes)
* [Charging the SLA](https://youtu.be/wA8UTF0mKBY?t=689)

# Batteries

The Husky is powered by two batteries:
* **Sealed Lead Acid (SLA)** battery powers the MCU and the motor drivers
* **Lithium Iron Phosphate (LiFePO4)** battery powers the rest of the system (including the primary and secondary computers)
    * ReLiON 24V060-GC2 [data sheet](https://www.relionbattery.com/products/lithium/insight-gc2-24v)
    * from the [InSight Series](https://www.relionbattery.com/insight)


### **Location and Accessibility**
**SLA:** located at the rear of the Husky behind a removable panel. Press the two two black buttons on the panel to open the panel. Inside, the SLA battery is removable by unplugging it from the MCU. (Demonstrated in [this video](https://www.youtube.com/watch?v=H6lcvtpEYzs&t=301s))

**LiFePO4:** located inside the robot and is NEITHER accessible nor removable. **Note: we need to verify its exact location.**


### **Charging**
The SLA battery has TWO methods of charging: internal and external. Clearpath provided two Mean Well GC120A24-AD1 chargers, one for external charging (red and black port connector) and one for internal charging while the SLA is connected to the MCU (custom grey port connector labeled "LEAD ACID"). Instructions for both methods are given below, but external charging is highly recommended for safety. 
1. **Internal Charging:** Locate the Mean Well GC120A24-AD1 charger with a customized battery connector (large grey piece labeled "LEAD ACID"). While the SLA is internally connected to the MCU, connect the charger to the port on the rear of the Husky labeled "LEAD ACID". 
2. **External Charging:** Locate the Mean Well GC120A24-AD1 charger with a red and black Anderson connector. Remove the SLA battery from the MCU and pull it out of the battery bay. Connect the charger to the battery, and then connect the charger to an AC outlet. (Demonstrated in [this video](https://youtu.be/wA8UTF0mKBY?t=689)).

***

The LiFePO4 must be charged internally, using the IC series charger provided by Clearpath ([user manual](https://8002792.fs1.hubspotusercontent-na1.net/hubfs/8002792/Manuals/Delta-Q_Technologies_IC-Series_Manual_710-0254Rev1.pdf)). FIRST, follow [these instructions](https://support.delta-q.com/hc/en-us/articles/360016475772-Changing-Algorithms-on-IC-Series-Chargers) to ensure that the charging mode is set to **P269**, according to the [this mode guide](https://support.delta-q.com/hc/en-us/articles/14188856858893-Choosing-an-Algorithm-for-a-Lithium-Battery) and correspondence with Clearpath support. Next, connect the plastic end connector labeled "LITHIUM" into the corresponding charging port on the rear of the Husky. When the battery indicator on the charger is filled and solid green, the battery is finished charging. **ALWAYS unplug the charger from the AC outlet BEFORE
unplugging the charger from the battery!**

> Note that the LiFePO4 charger's user manual warns that a battery management system (BMS) MUST be used to ensure charging safety. According to the ReLiON InSight series website, a BMS is already installed inside the battery. 

> _**Finally, note that if an error message flashes on the charger's display, reference [this support page](https://support.delta-q.com/hc/en-us/articles/360044018472-IC-RC-ICL-Series-Faults-and-Error-Codes) to decipher the error code.**_




# Status Panel

On the rear of the Husky, there is a [status panel](https://docs.clearpathrobotics.com/docs/ros1noetic/robots/outdoor_robots/husky/user_manual_husky/#status-panel) that includes:
1. Battery Status (**This ONLY monitors the SLA**)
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

