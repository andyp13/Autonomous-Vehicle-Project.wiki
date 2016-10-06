#Hardware for AVC 2017
So, we have a few options here. All options have a IMU(A set of three sensors: Compass, Gyroscope, and Accelerometer) in order to measure movement speed, an encoder (a device to measure RPM of motor and in a RC car that can be directly related to MPH). 

##Option 1  ***We are going to start here***
We go similar to what we did this year. Go all out dead reckoning.
###The Good
* The winner capped to use this method
* Easy to program (once calibrations are done)
* Very cheap
###The Bad
* Not really autonomous
* Lots and lots of calibrating once we get there


##Option 2
A set of ultrasonic sensors sitting at the front of the car. 
###The Good
* It allows unto know where the hay bails and other opticals are on front and side
* Still fairly easy to code
* Does not require a lot of processing power (ATmega)
* Pretty Cheap
###The Bad
* Still not really autonomous
* Ultrasonic sensors give you an average of the area, and if the side is on an angle, does not really work.

##Option 3
UltraSonic and GPS
###The Good
* We first stage of autonomous driving
* Still prolly could still use an ATMega
* Cheap
###The bad
* A bit more complicated to code
* Could be argued that the car actually makes a decision. 
* This is where ultrasonic can be an issue (GPS waypoint vs obstacle)

###Option 4
LiDar and  GPS
###The Good
* We will get a 360 degree laser mapped area around the car.
* Allow us to see every obstacle around the vehicle
* Truly Autonomous

###The Bad
* Will need more power (SAM_32) I would suggest [Arduino MKR1000](http://www.mcmelectronics.com/product/83-17704?utm_medium=cse&utm_source=bing&utm_campaign=bing&scid=scbplp8271745&sc_intid=83-17704)($35)
* Difficult to code
* Expensive ([LiDar](https://www.seeedstudio.com/rplidar-a2-the-thinest-lidar-p-2687.html) itself is $450, and some stuff to manage power)