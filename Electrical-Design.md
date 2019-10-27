# Electrical Design

The electrical subsystem of YawYaw is powered from a Teensy 4.0 microcontroller. The Teensy 4.0 was chosen to run the YawYaw as it is one of the fastest controllers on the market while also having a small form factor. These properties made the Teensy 4.0 advantageous for usage on the challenge as it would be able to handle the processing requirements of the task while also being able to fit into the required form factor. 

An inertial measurement unit (IMU) was selected for YawYaw as it would enable the reading of an input from the movement of the user’s head, one of the core requirements of the challenge. The LSM9DS1 IMU was specifically selected for the project as it was available for use by Team YawYaw and provided all the necessary data inputs needed to adjust the camera’s FOV.

DRV8871 motor controllers were chosen for their compatibility with the gearmotors used for mechanical movement and their availability to Team YawYaw. The motor controllers are used to provide precise power to the motor and control the specific direction the sensor array faces. 

Two trimpots were used on YawYaw to act as encoders for the two axes of rotation. The trimpots provide a measurement of the sensors’ location and enable the software subsystem to correctly set the position of the sensor array. 

A 5V voltage regulator was used to convert the output of a 9V battery to a voltage level safe for the Teensy 4.0. 

Following the selection of the electrical components, a schematic was created in EAGLE. However, limitations in Team YawYaw’s manufacturing capabilities prohibited the team from fabricating the PCB for YawYaw and a breadboard was created to address the team’s electrical needs. 