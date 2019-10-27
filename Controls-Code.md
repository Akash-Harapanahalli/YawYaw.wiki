# Code

YawYaw uses a Teensy 4.0 microprocessor to communicate with the LSM9DS1 IMU over Serial Peripheral Interface (SPI). To pan and tilt the sensor array, YawYaw utilized two Pololu 100:1 Micro Metal Gearmotor HPCB 6V together with two 10K ohm linear potentiometers to track their position. 

Like mentioned before, the Teensy reads sensor data off of the the IMU using SPI, a standard communication protocol. However, while the IMU had a library, its actual usage ends up taking a multitude of function calls. As a result, Team YawYaw decided to make a wrapper class for all future calls to the IMU. 

The LSM9DS1 is a $15 IMU, and as a result does not have perfect sensor readings. In fact, when the team first watched the sensor readings off the gyroscope (in terms of degrees/sec), they were surprised to see that there was drift in the range of +/- 5 deg/sec! Gyroscopes return an angular velocity, so the integral accumulates this slight error to make a decent effect over time. After some research, they came across this link: https://cache.freescale.com/files/sensors/doc/app_note/AN3461.pdf that explained how to use the three axis accelerometer data to filter the gyroscope data.  

By comparing the gravity vector to the accelerometer vector, the pitch can be found. While data may be slightly erratic in the short term, its long term readings are much more reliable than the gyroscope. The ratio of 0.95:0.05 ensures that the accelerometer only affects the readings in the long term. 

To control the motors, YawYaw uses the DRV8871 3.6-A Brushed DC Motor Driver. To control the speed of the motor, Pulse Width Modulation (PWM) is used on the signal pins of the motor driver. To avoid having to manually control the pins, a MotorDriver class was created. 

Finally, the motors’ positions are tracked using the 10K ohm linear potentiometers. Their analog output is converted into degrees through a conversion formula, and used in conjunction with the degree output from the IMU. A PID (Proportion, Integral, Derivative) Controller was used with each motor/potentiometer combination to move motors to the desired angle. 



 