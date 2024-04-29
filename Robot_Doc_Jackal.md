This page is for Jackal robots at Monash Robotics.

# Basic Information
##  MONU03(J1) Jackal (Updated on 2024.04.25)
* Robot Computer
  * Ubuntu 22.04.4 LTS (check with lsb_release -a)
  * Ros2: Humble
## MONU03(J2) Jackal (Updated on 2023.01.26)
* Robot Computer 
  * Ubuntu 18.04.6 LTS 
  * ROS1: melodic

# Availability
* Book Calendar: https://calendar.google.com/calendar/render?cid=monash.edu_360n3fbf7ee979ld1klksr2s2o@group.calendar.google.com 

# Official Documentation:
* https://clearpathrobotics.com/jackal-small-unmanned-ground-vehicle/ 
* https://www.clearpathrobotics.com/assets/guides/kinetic/jackal/index.html (with tutorial to reset the joy-stick connection)

# Non-official Guide:
## Connect Joystick:
* Follow the tutorial to connect joystick: https://docs.clearpathrobotics.com/docs/ros1noetic/robots/outdoor_robots/jackal/tutorials_jackal/#jackal-software-setup 
  * https://www.clearpathrobotics.com/assets/guides/foxy/jackal/JackalControllerPairing.html 
  * If the joystick is found in bluetooth, try to remove it with remove <MAC Address> and repair. The MAC adress can be found in the item end with Wireless Controller. 
  * If it shows connected and immediately disconnected, check if you run trust <MacAddress>.
* If you cannot find the wifi base, check if it’s a flat battery.
* Joystick control:
  * Low speed: Press L1 + Left Thumbstick
  * Turbo speed: Press L1 + Press L2 + Left Thumbstick (Note: hold L1 and L2 together)

## Jackal 2 Bios Battery Replacement:
* Robot Computer cannot boot automatically with the prompt (`Bios Date and Time some date in 2019. UEFI Defaults have been loaded. Press F2 or DEL to setup or F1 to continue`)(Problem fixed on 2024.01.26)
  * This problem is caused by a flat CMOS battery. To solve this just replace it with a new CR2032 3V Battery 
  * Any CR2032 3V Battery should work.
  * If you can not find a bios battery with a Molex 2 pin connector plug, use the old one with some tapes by following https://www.youtube.com/watch?v=oOhcHiSdhZo.
  * <img src="https://github.com/MonashRobotics/MonashRoboticsWiki/blob/8f73f102e449a8c45eb78625c63e371f302c2c2b/images/jackal/Jackal_2_Bios_Battery_old.jpg" alt="old" width="300"/> => <img src="https://github.com/MonashRobotics/MonashRoboticsWiki/blob/8f73f102e449a8c45eb78625c63e371f302c2c2b/images/jackal/Jackal_2_Bios_Battery_new.jpg" alt="new" width="300"/>


