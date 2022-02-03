# Project Overview

Build a full-stack distributed system that enables users to query and visualize weather data from NEXRAD.

Following are the functionalities that our system must provide:

1. A web based front-end that users can use to access our services.
2. Aunthentication system to login to our system
3. Detect storms
4. Perform storm clustering
5. Perform weather forecasts.

High-Level Architecture

![Architecture Diagram](https://github.com/airavata-courses/CloudElves/blob/project_1/feature_registry/madhavan/docs/arch.jpg)

The components of the architecture and their functionalities are as follows:

* **UI**: Acts as the interface for the users to interact with our system.
* **API Gateway**: An API gateway is an API management tool that sits between a client and a collection of backend services. An API gateway acts as a reverse proxy to accept all application programming interface (API) calls, aggregate the various services required to fulfill them, and return the appropriate result.
* **Data Ingestor**: Microservice that accepts user inputs - Date, Time, and NEXRAD station name - and outputs a URL corresponding to file containing weather data.
* **Registry Service**: A central microservice that registers every action performed by the system and logs it. Also, it makes these logs queriable by users.
* **Forecast Service**: Microservice that gives a weather data file, analyses it and detects a storm using characteristics such as reflectivity. This can be done using existing C++ libraries or approaches such as Connected Component Analysis. This Microservice also groups all the storm events detected into spatial clusters using a Density-based clustering algorithm. It can be achieved using existing C++ libraries. Further, it determines whether or not to run weather forecasts and performs actual weather forecasts based on trigger by forecast trigger service.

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
* Decide on the database used and finalize database design.
* Come up with APIs to be used to expose data available in the database.

## API Gateway (Madhavan Kalkunte Ramachandra)
* Understand how API gateways work and their functionalities.
* Figure out what are the available options and decide which suits our use case.
* How to configure and deploy it in a containerized fashion

## Data Ingestor (Ayush Sanghavi)	
* Figure out the URL formation to access weather data given user input and validate the formed URL.
* Determine how to pass this information along to storm detecter microservice

## Forecast (Ayush Sanghavi)
* Understand how to decide whether to run forecasts or not.
* Understand how to mock these decisions.
* Understand how to group storm events into spatial clusters using a Density-based clustering algorithm.
* Basic track: Understand the output data format and how to mock it
* Understand how to run weather forecasts and what the output will look like.
* Mock the output for weather forecast data.

# Deploying the weather forecast system:

## Database setup
We are using postgres as our database to store user details and logs of user activities.

Postgres can be set up in a docker container with following steps:

## pull the docker image
```
docker pull postgres
```

## run the docker container
```
docker run --name elves-postgres -p 5000:5432 -e POSTGRES_PASSWORD=cloudelves -d postgres
```

## Registry Microservice
Next, we must set up the registry microservice, which is responsible for storing user details and logs of user activities.

To set up the registry first clone the [CloudElves](https://github.com/airavata-courses/CloudElves.git) repository and checkout [Homework1-release-registry](https://github.com/airavata-courses/CloudElves/tree/Homework1-release-registry) branch by running the below commands:

```
git clone https://github.com/airavata-courses/CloudElves.git
cd CloudElves
git checkout Homework1-release-registry
```

Then, run the following command to build a runnable jar and docker container from it.

**Note: Following commands needs to be executed from the root directory of project (same level as pom.xml)**
```
mvn clean package
```

this will create a runnable jar in the target/ folder

create the docker image with the following command:

```
docker build -t cloud-elves/registry .
```

The docker image can be executed with the following command

```
docker run -d --net=host --name registry  cloud-elves/registry
```

**PS: above command will run registry microservice on port 8080, you can verify by hitting the [health endpoint](http://localhost:8080/actuator/health)**

## Ingestor Microservice


```
docker build -t cloud-elves/ingestor .
```

The docker image can be executed with the following command

```
docker run -d --net=host --name ingestor  cloud-elves/ingestor
```

**PS: above command will run ingestor microservice on port 8000, you can verify by hitting the [health endpoint](http://localhost:8000/health)**


## Forecast Microservice


```
docker build -t cloud-elves/forecast .
```

The docker image can be executed with the following command

```
docker run -d --net=host --name forecast  cloud-elves/forecast
```

**PS: above command will run forecast microservice on port 8001, you can verify by hitting the [health endpoint](http://localhost:8001/health)**


## Gateway Microservice
Next, we must set up the gateway microservice, which is responsible for exposing user-facing APIS.

To set up the gateway first clone the [CloudElves](https://github.com/airavata-courses/CloudElves.git) repository and checkout [Homework1-release-gateway](https://github.com/airavata-courses/CloudElves/tree/Homework1-release-gateway) branch by running the below commands:

```
git clone https://github.com/airavata-courses/CloudElves.git
cd CloudElves
git checkout Homework1-release-gateway
```

Then, run the following command to build a runnable jar and docker container from it.

**Note: Following commands needs to be executed from the root directory of the project (same level as pom.xml)**
```
mvn clean package
```

this will create a runnable jar in the target/ folder

create the docker image with the following command:

```
docker build -t cloud-elves/gateway .
```

The docker image can be executed with the following command

```
docker run -d --net=host --name gateway  cloud-elves/gateway
```

**PS: above command will run gateway microservice on port 8082, you can verify by hitting the [health endpoint](http://localhost:8082/actuator/health)**


## Frontend / UI

Finally, we can deploy the UI with the following commands

```
docker build -t cloud-elves/ui .
```

The docker image can be executed with the following command

```
docker run -d --net=host --name ui  cloud-elves/ui
```

**PS: above command will run gateway microservice on port 3001, you can verify by hitting the [UI endpoint](http://localhost:3001/home)**