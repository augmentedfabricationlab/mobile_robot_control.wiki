In case the robot wheel is stuck outside the operational window.
Can be verified using:
`screen -r bringup`

## Connecting the laptop to the motor driver:
Using a mini-usb cable, connect to the driver board that is the issue. 
* Commonly the back left wheel (illustrated in the image below)
##### IMAGE OF THE MOTOR DRIVER #####

## Starting DriveWare:
DriveWare can be downloaded here: https://www.a-m-c.com/driveware-7-4/
To control the motor(driver) open DriveWare.
* For Interface select "USB"
* Press the refresh button next to Drive Address
* Press Connect
<img width="959" alt="image" src="https://github.com/user-attachments/assets/34ba25c5-e948-4bac-be7d-9bf91e281cbe" />

## Position Limits:
Here the minimum and maximum value for the motor encoder are set.
Generally this value should not be changed, when removing the constraint, ensure the target and measured positions are accurate using the "Multimeter".
#### CAUTION: 
Removing or changing the position limits can cause the wheel to go to whichever target was set previous or is actively set by the onboard computer. 
<img width="960" alt="image" src="https://github.com/user-attachments/assets/48027cb1-ed35-4ef8-9fef-a91264ded2af" />

## Scope:
Used to jog the wheel
* Set the waveform generator to Target: Position Command
* Enable bridge in bar at the top (green button)
* Turn the waveform generator on (On/Off button)
* Change the offset value in small increments (check for direction in position limits), press Enter to confirm

<img width="960" alt="image" src="https://github.com/user-attachments/assets/90f6acec-a4fe-4f55-bc52-710f40b44b95" />

## Multimeter:
Check the "Position Measured" and "Position Target"
<img width="960" alt="image" src="https://github.com/user-attachments/assets/a42411f4-cfc4-4400-a4fa-d67407276183" />