# Project Overview

Build a full-stack distributed system that enables users to query and visualize weather data from NEXRAD.

Following are the functionalities that our system must provide:

1. A web based front-end that users can use to access our services.
2. Aunthentication system to login to our system
3. Detect storms
4. Perform storm clustering
5. Perform weather forecasts.

High-Level Architecture

 << Architecture diagram needs to be updated >>

The components of the architecture and their functionalities are as follows:

* UI: Acts as the interface for the users to interact with our system.
* API Gateway: An API gateway is an API management tool that sits between a client and a collection of backend services. An API gateway acts as a reverse proxy to accept all application programming interface (API) calls, aggregate the various services required to fulfill them, and return the appropriate result.
* Data Ingestor: Microservice that accepts user inputs - Date, Time and NEXRAD station name - and outputs a url corresponding to file containing weather data.
* Storm Detection: Microservice that given a weather data file, analyses it and detects a storm using characterstics such as reflectivility. This can be done using existing C++ libraries or approaches such as Connected Component Analysis.
* Storm Clustering: This Microservice groups all the storm events detected into spatial clusters using Density based clustering algorithm. It can be achieved using existing C++ libraries.
* Forecast Trigger: A microservice that determines whether or not to run weather forecast.
* Weather Forecast: A Mircroservice that performs actual weather forecast based on trigger by forecast trigger service.
* Registry Service: A central microservice that registers every action performed by the system and logs it. Also, it makes these logs queriable by users.

# Task Breakdown

For all the microservices following are the common tasks. 

* Decide on programming language
* Figure out the build framework and how to containerize it.
* Decide on communication to and from this service.
* Come up with API input and output formats.

Following lists specific tasks related to each microservice.


## UI and User Authentication (Navkar Shah)
* Come up with the UI design.
* Decide how to work with Authentication
* Advanced track: using - http://arm-doe.github.io/pyart/ to plot weather data

## Registry (Madhavan Kalkunte Ramachandra)	
* Decide on database used and finalize database design.
* Come up with APIs to be used to expose data available in database.

## Data Ingestor (Madhavan Kalkunte Ramachandra)	
* Figure out the url formation to access weather data given user input and validate the formed url.
* Determine how to pass this information along to storm detecter microservice

## API Gateway (Madhavan Kalkunte Ramachandra)
* Understand how API gateways work and thier functionalities.
* Figure out what are the available options and decide which suits our usecase.
* How to configure and deploy it in a containerized fashion

## Forecast Trigger (Ayush Sanghavi)
* Understand how to decide whether to run forecasts or not.
* Basic track: Understand how to mock these decisions.
* Advanced track: Understand how to make these decisions using data.

## Storm Clustering (Ayush Sanghavi)	
* Understand how to group storm events into spatial clusters using Density based clustering algorithm.
* Basic track: Understand the output data format and how to mock it
* Advanced track: How to port existing C++ libraries to achieve the same task.

## Weather forecast (Ayush Sanghavi)	 
* Understand how to run weather forecast and what the output will look like.
* Basic track: Mock the output
* Advanced track: Invoke apache airavata api to laucn WRF application and track progress.

## Storm Detection (Ayush Sanghavi)	
* Understand the data provided by the NEXRAD weather data and how we can detect storm using it.
* Basic track: Determine how to mock the data and output dummy kml.
* Advanced track: Figure out how to port existing C++ libraries to achieve the same task.


