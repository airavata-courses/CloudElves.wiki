# Project Overview

Build a full-stack distributed system that enables users to query and visualize weather data from NEXRAD.

Following are the functionalities that our system must provide:

1. A web based front-end that users can use to access our services.
2. Aunthentication system to login to our system
3. Detect storms
4. Perform storm clustering
5. Perform weather forecasts.

High-Level Architecture

![Architecture Diagram](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=arch#R5Vpbd9o4EP41OWf3AY5t%2BcYjkJJmz3ZPtmS3m6ceYQujjbFYWwTSX78jWzK2pSQkBUpbcsEaXT3fNyNppAs0Xm6vcrxafGAxSS8cK95eoMsLx7GRZ8GXkDxWkiBAlSDJaSwL7QRT%2BoVIoayXrGlMilZBzljK6aotjFiWkYi3ZDjP2aZdbM7Sdq8rnBBNMI1wqks%2F0ZgvKmmoXkvI3xOaLFTPtiVzllgVloJigWO2aYjQuws0zhnj1dNyOyapUJ7SS1Vv8kRuPbCcZHyfCvFwjrK%2Fr%2B561yPuXDl%2FLifrec%2BvWnnA6Vq%2BsBwsf1QawMWqUuycbgm0NVqRnC4JJznIoAtAgtzsRKMFX6aQY8MjTmmSwXMEQyzzah1YkIhxsRANlolihSOaJbdsBQIEAroskVHfl3SZwLuldAb%2FccTpA%2Fkc0xxGxvJHEMWY4xkuSL94SKCWrhyprweSc7JtiKSyrgiDFxBNWTIXBV7flmSV5PUCieVmR4Vg0FeUXjSI4A0kByX%2Fkrr9HUTwIFF6BWIOMkDmp7zSYQbPCS8VUMlmSgDKJQUoS2VA57NuYZC12%2BhQIWfrLK4h2ywoJ1PATeRuwPzb4M9pmo5ZyvKyLppMQssqkeY5uyeNnMtgMCpzkhzHFABr5M3Lz2EAtZUlSjRdV0fTVgg3sfStY2HpPolljU1OElqUnZlw%2B6EAQujsAPJeBmjOwAvhQji4bwdRHAxmp4DIc88OItMU1oFoeHMNJa4wJxt8fEMKLfFzfCycQdD3WmjUa40GGg7yTolG8BwaDQ37%2F63FwmeU0oz01NCGUMQW76RyFT7vb29vxMAc6%2BO76e3hEazsSS3wkI5p7JEwdpuLFttkhqEzQ75%2FIFNrWxoyWFqADJbmHA3b8GVLm%2BQMlnpZDB38dV3n5ir7l48E1m6%2FTX89uhEiNBhMJiaM%2FCgks%2FkJZjOvbZy%2BwVM6p%2FSUiizPLfYBuqHYNYlFe4qLgkZtLbchIVvK%2FxHPYLNV6k6WE8%2BX20axy0eZeFKzBVvnEdmDfxznCeF7TAkkbu3tdKQaUHgGJJQsJykWG47WcE3wyB5uGIV32xFhoG0kkN0BuXp5WbG5ieu05bpaWxphKv1obZWcqV%2F%2BK2ikLOGb0gjYkz%2FKSr5Ki2o9q2%2FZgZLsKpepVu3GpvVrmenvy0x0VswEH6UxE72RmU6oMzM8MTOdc2DmKWjknhWNXMftD5qfNgsGb2WUA4xqNttml%2BuG%2FUF4WoKZYi%2Ff1PU1PZ%2F1gtM7BTG9n4GYzzfreif2eqYg0j6kLGBg%2FDVcfYJ39tF49536wx6QoB8GLVZ43VXavmTr2YHeWHf5eGyK6WGwG1bwJCeFRjXYHXHT5lrtsjKWkc52TYq00wKx16IRTocyY0njWHRj3Aq2udrapj9JwFds5sLOZs6RRt9glG9gVHc1dbjN3B4nN8U94dFCamQlyFGOwhvBL4xrXP15UHQsJH3hvTWhSRboQlsvBl%2B2qYeu0CQLdKGtFxMpNeq20CQLPH3E3dq2obbdqQ2%2FaMTWXISuxvWxo1WGglvRBPiZCEhNkQbfGiIUNPIuy8MsyrLSIHJBqm5MwwkC2%2FZNMY06btE6U1P28zuekRQMlsrmZ4xztjQYGBenb7odNqMs8IbykNZ2VFoyTnSpHRYWC7wSmcttIg6I%2B3hTuH3wG6X3u47EeEaQrJ7apQp0oHMf3297z9DWbDcIddsNwmPZrilI%2BmPM2Og73QlXSzrPUh%2B7w5g3rxTb08bJJ249ZPsH2YLHAdnw0xT%2BT9FPMoPbQWcGN5zlH2sGH%2FLCXxXew%2FXg%2FsOnm7vRv7Q36%2B0RRlPOU92FaEBidt0vevxUZIxwdJ%2BU2jZNIWVnQ%2BXHjU5d3clYcC6u4QzLo5lJFGd2n4Ijn1PAMe9H0GN1MQO%2BhBwWi5Ns%2FcBSLFTnhls3lJc5qrz7ZJV8pjFgTPljf5UlB4DdV5s8temzdNjrOztN3GvhwYF%2Fa5Tq1d5fxhZUNOHuohlnOEXw6jnen4njr6%2F0SH7Yb3X1fud2id11HIdz9Ua1Pn0taHcMvuYLYVwRLt3CPkdw5zEXHMAPdHGuLxg2aBae0v3vcfXnirEENARTNQD3c8EV2B1rMpyeHmi2huTuEmZljburrOjd%2Fw%3D%3D)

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