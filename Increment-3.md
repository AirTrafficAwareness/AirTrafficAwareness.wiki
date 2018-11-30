# Project Increment 3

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

Our prioritized features are to determine potential collisions with other aircrafts and warn the user based on which zone they’re in (watch, warn, and danger). This will be an hybrid app used with an ADS-B ground station and potentially any ADSB-Out receiver . During the first interval we successfully built two Ground Stations and have pulled useful flight data from the Ground Station and the Flight Aware API for processing. During the second interval we successfully built the individual components of the application (Client, server, engine, simulation, dump1090). For final iteration we are going connect each component and iterate through builds until we are satisfied with the application.

### Schedule for Final Sprint – ends 12/07:

Unit test design and testing is TBD after increment 2. This increment will be focused on turning raw data into the required metrics needed for the application UI. As well as application Architecture

Work will continue on the client app, adding a flight/airplane selector to allow the user to specify the airplane of interest. The client will communicate with the server using WebSockets.

### Burndown chart: 
![Burndown chart](https://github.com/clszz6/CS551_Project_11/blob/master/screenshots/burndown%20increment2.png)

## Second Increment Report
### Simulation:

#### Collecting input data
To collect input datasets for testing the application and proof of concept, we needed to use the API provided by FlightAware, FlightXML2.0. This API allows for us to pull real time data from all airplanes within the United States and other aeronautical metrics. Using the SearchByBirdsEye endpoint, we created a search query to GET request live ADBS data from all moving aircrafts within a determined 3-dimensional area in JSON format. Using spatial geometry, we were able to plot dummy flight routes nearby Newark (EWR) and Los Angeles (LAX) airport. At the same time, we created a dummy airplane which was on the dummy flight route and inserted it into the ABDS data during collection. We reformatted the JSON to emulate what the 1090-dump data looks like so that the server can interpret both subsets of data without major modification. 
#### Datasets
We collected 5 sets of data, each with a refresh rate of 1Hz and a 5 minute flight path. All flight plans have a constant heading, speed and altitude for simplicity, if need be at a later date we can simulate a more complicated flight plan (Take-off or Landing in around an airport for example). The flight plans can be split into 3 categories, slow, regular and fast. There are 2 fast flight plans (above 800 mph), 2 regular flight plans (between 300 and 800 mph) and 1 slow flight plan (below 300 mph). This gives up options and allows for a more robust testing dataset for fine tuning the engine and proof of concept. 
#### Serverside
The data was collected using a python script and saved to 5 separate files in JSON format. Where each JSON array holds x number of airplane objects depending on how many airplanes were in the area at time of collection. The reason why we don’t pull live data for each test is because making calls to the FlightAware API is not free, and we have a budget. On the server we include typescript file SimulationConstructor.ts which is a Simulation class that extends the airplaneProtocol class. The Simulation class opens the Test Case JSON file and iterates through the list of JSON arrays, returning them in order one by one every time the onRecievedData method is called. This passes the JSON array of airplanes to the engine to be processed.
#### Considerations
Due to the nature of FlightXML API, most airplanes are not updated every second, with regular updates usually only happening every few seconds (NOTE: Our dummy airplane refresh rate, and GET Call refresh rate is fixed at 1Hz). Compared to Dump1090, where the refresh rate is capped at 50Hz, it creates a rather large discrepancy between the test cases and actual refresh rates of the airplanes. At this point in time we do not know what the actual refresh rate of the ADBS-B Input receiver is in actual flight, and while it is capped at 50Hz we do believe that this is 'best case scenario' and realistically will average out to a refresh rate closer to 1Hz due to multiple factors. The issue of variable refresh rates can be partially satisfied with projecting airplane flight paths at each datapoint within the engine. This implementation will be tackled in the final iteration.

### Existing Services/REST API

We will be using Flight Aware’s API the FlightXML2.0. This package allows for us to pull ADS-B and MLAT live data from all aircrafts in US airspace. This includes position, speed, flight details and other flight information. The API will allow us to locate all flights within a chosen distance from a specified location. This will be used in the simulation of our product, which will allow us to show the client the performance of our application in flight (we cannot show a live simulation since this would require two pilots and planes flying in close proximity).


### Client App

The client app is just a working prototype at this point, but it accurately reflects the desired end product. Currently, the client does not connected to the server, but once connected it will update flight paths in real time.

The client app is built with the Ionic framework using SVG for rendering the UI.

### Server

The server is responsible for gathering flight data and calculating flight traffic. Flight data can come from either Flight Aware, or Dump1090 running on a Raspberry PI pulling ADS-B data. Flight traffic is calculated using our TCAS Engine. 

The server uses generic interfaces to handle inter-component communication. This allows us to replace any component with a new implementation without causing breakage (e.g. the engine can be fed by either dump1090 or flight aware).

The server is build with NodeJS, TypeScript, ExpressJS, and WebSockets.

### Detail Design of Features:

#### Wireframe
![simulated data](https://github.com/clszz6/CS551_Project_11/blob/master/UI%20Design/SimulatedData@2x.gif?raw=true)

#### Class Diagram
![class diagram](https://github.com/clszz6/CS551_Project_11/blob/master/screenshots/class%20diagram.png)


#### Sequence


### Testing: We will be using mocha tests to test that the functionality of the application is right. 

### Implementation:

The project is a hybrid application used for both android and ios mobile devices. We are going with the ionic framework because it is open sourced and it quickly growing meaning there will be a lot of resources to help us through the project.
There will be ground stations that will either send real data or simulated data which will then be read into the engine and then and transferred to the front end.

### Project Management

 - **Tonderai Kambarami**

	**Work Completed:** Created 5 dummy flight plans and collected simulation input data points. Created the server side component which reads the simulation data from file and sends the json airplane objects to the engine in sequence. 

	**Time Taken:** 7 hours 

	**Work to be Completed**: 

	**Estimated Time**: 
	
 - **Cameron Knight**

	**Work Completed:**
	- Built working client side prototype. Added to existing Ionic app, uses SVG for graphics and MouseEvents to simulate flight paths.
	- Created framework for server components. TypeScript driven NodeJS server, uses ExpressJS and WebSockets for client communication.
	- Designed TypeScript interfaces to facilitate inter-component communication (e.g. DataSource > Engine > Client).

	**Time Taken:** ~16 Hours

	**Work to be Completed:** 

	- Update client to process incoming flight data.
	- Add flight select or to client.
	- Design and implement client/server WebSocket protocol.

	**Estimated Time:** 20+ Hours

 - **Christian Skinner**

	**Work Completed:** Created engine for processing the data coming in. Currently gathers distances the airplanes are from the users airplane. First failed implementation was a KD Graph for gathering the distances/ location to map to pixel/ zone the plane is flying in, It was a little to complex to implement although time complexity is O(log)n which scales very nicely. With more thought, realized simplicity is better right now so it was moved to using the haversine formula O(n) to get the distances between 2 points (latlong). Researched/uncompleted mapping latlong to pixel.

	**Time Taken:** 15 hours

	**Work to be Completed:** Finish up mapping latlong to pixels, Start/Finish Predictive crash's and crash avoidance for the system. Add mocha unit tests for the engine to prove functionality is correct.

	**Estimated Time:** 20-30 hours

 - **Merwan Abdelmajeed**

	**Work Completed:** Created an api to receive live aircraft data from Dump1090 running inside ADS-B ground station, process the signals and produces usable JSON and send it to the engine for further processing.  

	**Time Taken:** ~ 8 Hours 

	**Work to be Completed:** 

	**Estimated Time:** 

### Issues and Concerns: We might not be able to test the application in real time with a real flight.



## Bibliography 
https://flightaware.com/commercial/flightxml/
https://pymodes.readthedocs.io/en/latest/
https://www.faa.gov/nextgen/programs/adsb/faq/#g1
https://en.wikipedia.org/wiki/Traffic_collision_avoidance_system