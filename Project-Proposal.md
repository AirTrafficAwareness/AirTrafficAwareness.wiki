
# Project Preposal

Traffic Collision Avoidance System

Team 11

Tonderai Kambarami, Merwan Abdelmajeed, Cameron Knight, Christian Skinner


## Motivation & Objective:
The Federal Aviation Administration (FAA)  is requiring all aircraft in the USA to include a Traffic Collision Avoidance System (TCAS) using ADS-B/Mode-S signals by 2020. Using open source ADS-B Input data we would create a moving airspace which represents an aircraft on a flight plan. The system would calculate flight paths of other aircrafts within a predetermined watch radius. Following the RFP provided to us for this project by the client (Raj) the guidelines are as follows:

1) Become knowledgeable on the open source ADS-B IN project for Raspberry Pi (Dump 1090)
2) Build an ADS-B ground station
3) Provide a way to emulate (input) a flight (vector, altitude, air speed, position)
   a. Code would inject flight data into the Dump1090 data to emulate an aircraft’s data and periodically 
      update it according to parameters that are input.
4) Display “fake” flight along with other traffic
5) Display “fake” flight with aircraft’s airspace zone (color coded rings)
6) Develop code that takes ADS-B data and identifies those flights that present a hazard to the user’s flight
   a. Enter parameter’s for watch/warn/danger (distance, airspace separation)
   b. Display three rings for watch/warn/danger (blue tint, yellow tint, red tint circles)
   c. Flash aircraft that are in the yellow/red zone
7) Develop code that tracks and determines potential collisions with other flights and flash or otherwise alert “danger” conditions (i.e. another flight may be in the watch zone but on a flight path directly on line with user’s aircraft, it would be flagged as a danger)

## Significance:
As stated before, the FAA is requiring all US based aircrafts to include a TCAS system able to operate through ADS-B and Mode S signals. This system has yet to be designed, creating a potentially large market for an updated TCAS system.

## System Features:
The application is going to be based on an iOS platform. The portability of an iOS application allows the TCAS system to easily be accessed by pilots and aviation experts alike. Bluetooth capabilities provided through iOS will also be beneficial to connect to onboard sensors and equipment. 

## References:
https://www.faa.gov/nextgen/programs/adsb/faq/#g1
https://en.wikipedia.org/wiki/Traffic_collision_avoidance_system



# Project Plan


## Prioritized Features/Technologies: 
Our prioritized features are to determine potential collisions with other and warn the user based on which zone they’re in (watch, warn, and danger). This will be an iOS application used with an ADS-B ground station. During our first increment, we expect to have the ground station sending and receiving data successfully, have a skeletal iOS platform able to run on and iOS device, and have a basic UI layout displayed. 
Below is the screen shot increment 1.

![Team Increment 1](https://github.com/clszz6/CS551_Project_11/blob/master/screenshots/Screen%20Shot%202018-09-05%20at%2010.50.11%20PM.png)

## Schedule for Increment 1 – ends 9/28:
For all, Unit test design and testing is TBD after the first increment. This increment is for project setup and most of the development will be in increment 2 and 3.

## Tandi & Merwan: 
They are working in conjuction with each other to build the ADS-B groundstation receiver and to be able to decode the data in a useful and meaningful way for us to use later on.  This is needed because without the receiver, we wouldn’t be able to simulate the flights in real time. The design is based off of this tutorial, https://flightaware.com/adsb/piaware/build. 

![Merwan & Tandi Increment 1](https://github.com/clszz6/CS551_Project_11/blob/master/screenshots/Screen%20Shot%202018-09-05%20at%2010.50.43%20PM.png)

## Cameron: 
He is working on creating the UI wireframe and the UI wireframe and UI mockup/prototype for the project. This will be used to reference when we officially start creating the UI. We will have a solid idea of what the project UI should look like so UI development proceeds smoothly.

![Cameron Increment 1](https://github.com/clszz6/CS551_Project_11/blob/master/screenshots/Screen%20Shot%202018-09-05%20at%2010.50.49%20PM.png)

## Christian: 
He is working on becoming knowledgeable on the project/requirements, ADS-B systems, and aviation terminology to be able to discuss the project in deep detail, know the exact requirements needed, and to inform the rest of the team on the knowledge. This will be used to keep the project running on track and to have intelligent conversations with the client and other interested parties. He will also work on getting the iOS skeletal project up and running on an iOS device so development can start after the first increment.  

![Christian Increment 1](https://github.com/clszz6/CS551_Project_11/blob/master/screenshots/Screen%20Shot%202018-09-05%20at%2010.50.27%20PM.png)

## Increment 2 – ends 10/26: 
During this increment we plan to have the flight emulated successfully and rendering to the screen while displaying the other aircrafts in flight as well. The stories/issues for the team are TBD whenever increment 1 ends.

## Increment 3 – ends 11/30: 
During this increment we plan to display the 3 hazard rings for the user’s aircraft and determine potential collisions that could happen based off the user's trajectory and other aircrafts trajectories. The stories/issues for the team are TBD whenever increment 2 ends.

## Burndown chart: 
No chart is available because this Is the beginning of the project. No milestones/issues have been closed, therefore, no valid chart is available. 

![Burndown chart](https://github.com/clszz6/CS551_Project_11/blob/master/screenshots/Screen%20Shot%202018-09-05%20at%2010.51.05%20PM.png)
