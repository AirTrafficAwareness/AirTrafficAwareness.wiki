# Project Increment 1

## Traffic Collision Avoidance System
### Team 11 - Tonderai Kambarami, Merwan Abdelmajeed, Cameron Knight, Christian Skinner


### Motivation & Objective:

Our motivation and objective remained unchanged from the project proposal. The Federal Aviation Administration (FAA) is requiring all aircraft in the USA to include a Traffic Collision Avoidance System (TCAS) using ADS-B/Mode-S signals by 2020. Using open source ADS-B Input data we would create a moving airspace which represents an aircraft on a flight plan. The system would calculate flight paths of other aircrafts within a predetermined watch radius. Following the RFP provided to us for this project by the client (Raj) the guidelines are as follows:

1. Become knowledgeable on the open source ADS-B IN project for Raspberry Pi (Dump 1090)
2. Build an ADS-B ground station
3. Provide a way to emulate (input) a flight (vector, altitude, air speed, position)
	- Code would inject flight data into the Dump1090 data to emulate an aircraft’s data and periodically update it according to parameters that are input.
4. Display “fake” flight along with other traffic
5. Display “fake” flight with aircraft’s airspace zone (color coded rings)
6. Develop code that takes ADS-B data and identifies those flights that present a hazard to the user’s flight
	1. Enter parameter’s for watch/warn/danger (distance, airspace separation)
	2. Display three rings for watch/warn/danger (blue tint, yellow tint, red tint circles)
	3. Flash aircraft that are in the yellow/red zone
7. Develop code that tracks and determines potential collisions with other flights and flash or otherwise alert “danger” conditions (i.e. another flight may be in the watch zone but on a flight path directly on line with user’s aircraft, it would be flagged as a danger)


### Significance:

As stated before, the FAA is requiring all US based aircrafts to include a TCAS system able to operate through ADS-B and Mode S signals. This system has yet to be designed, creating a potentially large market for an updated TCAS system.


### System Features:

We have decided to create a hybrid application through ionic. This allows for more flexibility (If the application is housed in a standalone box like all other aircraft instrumentation or could be a portable application connected to the aircraft through Bluetooth/Wifi).

## Project Plan

### Prioritized Features/Technologies: 

Our prioritized features are to determine potential collisions with other aircrafts and warn the user based on which zone they’re in (watch, warn, and danger). This will be an hybrid app used with an ADS-B ground station and potentially any ADSB-Out receiver . During the first interval we successfully built two Ground Stations and have pulled useful flight data from the Ground Station and the Flight Aware API for processing. We will now be building a hybrid app through Ionic as opposed to a stand alone iOS app.


### Schedule for Increment 1 – ends 9/28:

Unit test design and testing is TBD after increment 2. This increment will be focused on turning raw data into the required metrics needed for the application UI. As well as application Architecture

#### Tondi & Merwan: 

Tondi will be focusing using the FlightXML2.0 API to create a simulated flight path usable for the simulation, while Merwan will focus on using the PyModeS API to use within the application. The goal is to be able to mirror the data and format of the data pulled from both APIs so that they will be both compatible with the application (for simulation and live mode). They both will also work on feeding the simple data for the application (flight position, direction, orientation) and determine what the scope of data being fed to the application will be.


#### Cameron: 

Cameron will be working on determining the architecture of the application. User Interface Design will continue with a working prototype. The prototype should allow for rapid changes in the UI for quick feedback. The prototype will be used for usability and affordance acceptance testing.

#### Christian: 

He will be working on finding/deriving the necessary equations needed to transform the raw data for the application. These equations will be used to determine flight risk areas based on speed and heading, as well as determine whether collisions are imminent based on flight data. He will also be working on providing the data in a meaningful way for the front end to use as well as implementing some much needed unit tests for the engine.

[[https://github.com/clszz6/CS551_Project_11/blob/master/screenshots/ZenHub_Increment1.PNG]]

### Increment 2 – ends 10/26: 

During this increment we plan to have the flight emulated successfully and rendering to the screen while displaying the other aircrafts in flight as well. 

### Increment 3 – ends 11/30: 

During this increment we plan to display the 3 hazard rings for the user’s aircraft and determine potential collisions that could happen based off the user's trajectory and other aircrafts trajectories. The stories/issues for the team are TBD whenever increment 2 ends.

### Burndown chart: 

No chart is available because this Is the beginning of the project. No milestones/issues have been closed, therefore, no valid chart is available. 

[[https://github.com/clszz6/CS551_Project_11/blob/master/screenshots/Milestones.PNG]]


## First Increment Report

As explained in project plan, we have built the Ground Station and have been collecting data for both the live application and the simulation. We have decided to build a hybrid application through ionic instead of a iOS application because of the versatility, and the significance of ionic within the course material. The application will be a single page (with a possible log in screen). The specifications of the applications remain the same as at the previous stage (warnings to the user for possible collisions, and Watch/Warning/Danger zones for proximity to other aircrafts) as they were determined by the client. Testing and Deployment will be discussed and determined towards the end of increment 2 and the beginning of increment 3. 

### Existing Services/REST API

We will be using Flight Aware’s API the FlightXML2.0. This package allows for us to pull ADS-B and MLAT live data from all aircrafts in US airspace. This includes position, speed, flight details and other flight information. The API will allow us to locate all flights within a chosen distance from a specified location. This will be used in the simulation of our product, which will allow us to show the client the performance of our application in flight (we cannot show a live simulation since this would require two pilots and planes flying in close proximity).

### Detail Design of Features:

#### Wireframe

![Wireframe](https://raw.githubusercontent.com/clszz6/CS551_Project_11/master/UI%20Design/Wireframe%402x.png)

#### Class Diagram

![Class Diagram](https://raw.githubusercontent.com/clszz6/CS551_Project_11/master/UI%20Design/Class.png)

#### Sequence

Sequence cannot be determined at this point. Additional data needs to be procured before a valid sequence can be estimated.

### Testing:

There hasn’t been any unit tests implemented in yet because the majority of increment 1 effort was spent for setting up the ground stations.
For the project, there are going to be unit test all throughout. For the front end to make sure that the rendering of the graphics is accurate. The engine will have unit testing to make sure the calculations are nothing but perfect.
The unit testing frameworks we are thinking about using are Jasmine and Karma.

### Implementation:

The project will be a hybrid application used for both android and ios mobile devices. We are going with the ionic framework because it is open sourced and it quickly growing meaning there will be a lot of resources to help us through the project.
There will be ground stations that will either send real data or simulated data which will then be read into the engine and then and transferred to the front end. We are also thinking to use a MVC or an MVP for the architecture.


### Project Management

 - **Tonderai Kambarami**

	**Work Completed:** Acquired a FlightXML2.0 API Key. Have determined the API endpoints required to get the data, built test scripts to pull the data and collected data around KCI Airport for later simulation. 

	**Time Taken:** 5 hours 

	**Work to be Completed**: Need to work on a method to convert raw data into a simulation. The idea has already been discussed and agreed upon. We will use Flight Aware’s API to simulate a ABS-B Out receiver and change our location on a ‘Flight Plan’ through around busy airspace. This will allow us to show the client how our application reacts during real time flight.
	
	**Estimated Time**: 10 hours?
	
 - **Cameron Knight**

	**Work Completed:** Created initial design documents (wireframe, mockup, and UML diagrams).

	**Time Taken:** 4 hours

	**Work to be Completed:** Begin prototype development based on feedback from designs.

	**Estimated Time:** 8 hours

 - **Christian Skinner**

	**Work Completed:**

	 - Finished setting up base ionic app that will be used for both android and ios mobile devices.
	 - Finished wiki doc for terminology.

	**Time Taken:**
5 hours

	**Work to be Completed:**
	 - Plan to create TCAS engine framework 
	 - Send json up to front end for real time rendering
	 - Implement Trajectory formulas for personal aircraft and surrounding aircrafts
	 - Implement Unit tests

	**Estimated Time:**
20 hours

 - **Merwan Abdelmajeed**

	**Work Completed:**

	 - Assembled the components of the ground station, installed linux operating system and    Dump1090 software. 
	 - Built a simple java code to extract the data
	 - For more details, check the following file: https://github.com/clszz6/CS551_Project_11/tree/master/Dump1090

	**Time Taken:** 5 hours

	**Work to be Completed:** Build an API to produce a usable data for the engine. 

	**Estimated Time:** 8 hours 

### Issues and Concerns:

The biggest issue we will have is making sure the simulation behaves how the application would in live flight. The API’s for the simulation and Live flight are different (PyModeS vs FlightXML) and will require specialized components for each to be compatible with our application. The good thing is that for the application to run we will only need to pull minimal data (Position data is the minimum requirement) which can be easily accessed with both APIs. We will ignore the hardware component for the time being and will run with the assumption that the aircraft will have a ground station (ADS-B Out receiver) already installed. Another issue that we have is 
Knowing the certainty of the ground stations staying up, we lose signal, the application will be useless.


## Bibliography 
https://flightaware.com/commercial/flightxml/
https://pymodes.readthedocs.io/en/latest/
https://www.faa.gov/nextgen/programs/adsb/faq/#g1
https://en.wikipedia.org/wiki/Traffic_collision_avoidance_system
