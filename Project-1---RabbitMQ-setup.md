# Prerequisites

Install docker-compose using this link - [docker compose](https://docs.docker.com/compose/cli-command/)

# Running RabbitMQ on docker

Have the following contents as part of rmq-docker-compose.yml

```
version: "3.8"
services:
    rabbitmq3:
        container_name: "rmq-forecast"
        image: rabbitmq:3.8-management-alpine
        environment:
            - RABBITMQ_DEFAULT_USER=elves
            - RABBITMQ_DEFAULT_PASS=cloudelves
        ports:
            # AMQP protocol port
            - '5672:5672'
            # HTTP management UI
            - '15672:15672'
```

## Deploy RabbitMQ

```
docker compose -f rmq-docker-compose.yml up
```

## Verify RMQ running

Access RMQ Management portal using - [RMQ Management Portal](http://localhost:15672)

Login: 

username: elves

password: cloudelves

****
# References
1. https://www.section.io/engineering-education/dockerize-a-rabbitmq-instance/
2. https://docs.docker.com/compose/cli-command/